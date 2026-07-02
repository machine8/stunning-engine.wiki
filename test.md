`#!/usr/bin/env python3
"""
Convert CDK C# CfnInstance blocks (from an Ec2ImportStack-style .cs file)
into the JSON config schema used for the non-dev-managed server list.

Usage:
    python cs_to_json.py input.cs > output.json
    python cs_to_json.py input.cs -o output.json

Notes / known gaps (fields the .cs doesn't contain, so they come out null):
  - AmiSsmParameter: the .cs has a resolved ImageId (ami-xxxx), not the SSM
    parameter path. Raw ImageId is kept under "_ImageId" for reference.
  - Prefix, OperatingSystem, CreateAlb, AlarmEmail, DomainName: not present
    in the CfnInstance block itself, left null for manual fill-in.
  - ExtraDisks[].Mount (drive letter): not derivable from DeviceName alone
    (e.g. "xvdg" doesn't tell you it's E:). Left null - fill in manually
    unless you have a separate device->mount mapping convention.
  - ExtraDisks[].Label: same, not present in .cs, left null.
"""

import re
import json
import sys
import argparse


def extract_balanced(text, start_idx, open_ch='{', close_ch='}'):
    """Given the index of an opening brace, return (substring, index_after_close)."""
    depth = 0
    for i in range(start_idx, len(text)):
        if text[i] == open_ch:
            depth += 1
        elif text[i] == close_ch:
            depth -= 1
            if depth == 0:
                return text[start_idx:i + 1], i + 1
    return None, start_idx


INSTANCE_HEADER_RE = re.compile(
    r'var\s+(instance\w+)\s*=\s*new\s+CfnInstance\s*\(\s*this\s*,\s*"([^"]+)"\s*,\s*new\s+CfnInstanceProps\s*',
)


def find_instance_blocks(text):
    """Find every CfnInstance(...) initializer block, ignoring surrounding class/namespace structure."""
    blocks = []
    for m in INSTANCE_HEADER_RE.finditer(text):
        brace_start = text.find('{', m.end())
        if brace_start == -1:
            continue
        body, _ = extract_balanced(text, brace_start)
        if body:
            blocks.append({'var_name': m.group(1), 'cfn_id': m.group(2), 'body': body})
    return blocks


def extract_field(pattern, body):
    m = re.search(pattern, body)
    return m.group(1) if m else None


def extract_tags(body):
    tags = {}
    for tm in re.finditer(r'new\s+CfnTag\s*\{\s*Key\s*=\s*"([^"]+)"\s*,\s*Value\s*=\s*"([^"]*)"\s*\}', body):
        tags[tm.group(1)] = tm.group(2)
    return tags


def extract_block_device_mappings(body):
    """Returns a list of disk dicts in declared order (first = root volume)."""
    disks = []
    bm_match = re.search(r'BlockDeviceMappings\s*=\s*new\[\]\s*', body)
    if not bm_match:
        return disks
    brace_start = body.find('{', bm_match.end())
    if brace_start == -1:
        return disks
    bm_body, _ = extract_balanced(body, brace_start)

    for pm in re.finditer(r'new\s+CfnInstance\.BlockDeviceMappingProperty\s*', bm_body):
        p_brace = bm_body.find('{', pm.end())
        if p_brace == -1:
            continue
        p_body, _ = extract_balanced(bm_body, p_brace)
        device_name = extract_field(r'DeviceName\s*=\s*"([^"]+)"', p_body)
        volume_size = extract_field(r'VolumeSize\s*=\s*(\d+)', p_body)
        encrypted = extract_field(r'Encrypted\s*=\s*(true|false)', p_body)
        disks.append({
            'DeviceName': device_name,
            'SizeGB': int(volume_size) if volume_size else None,
            'Encrypted': (encrypted == 'true') if encrypted else False,
        })
    return disks


def cs_block_to_config(block):
    body = block['body']
    tags = extract_tags(body)
    disks = extract_block_device_mappings(body)

    server_name = tags.get('Name') or block['cfn_id'].replace('instance', '', 1)

    root_volume_size = disks[0]['SizeGB'] if disks else None
    root_encrypted = disks[0]['Encrypted'] if disks else False

    extra_disks = []
    for d in disks[1:]:
        extra_disks.append({
            'Mount': None,       # not derivable from DeviceName - fill in manually
            'SizeGB': d['SizeGB'],
            'Label': None,
        })

    config = {
        'ServerName': server_name,
        'Prefix': None,
        'Role': tags.get('Role'),
        'AWSInstanceType': extract_field(r'InstanceType\s*=\s*"([^"]+)"', body),
        'OperatingSystem': None,
        'VolumeSize': root_volume_size,
        'EncryptVolume': root_encrypted,
        'CreateAlb': None,
        'AlarmEmail': None,
        'AmiSsmParameter': None,
        'ProjectId': tags.get('ProjectId'),
        'AWSAccount': tags.get('AWSAccount'),
        'DomainName': None,
        'ServerDescription': tags.get('Description'),
        'AvailabilityZone': extract_field(r'AvailabilityZone\s*=\s*"([^"]+)"', body),
        'ExtraDisks': extra_disks,
        # reference-only fields, not part of the target schema but useful for
        # manually filling in the gaps above / sanity-checking the import
        '_ImageId': extract_field(r'ImageId\s*=\s*"([^"]+)"', body),
        '_SubnetId': extract_field(r'SubnetId\s*=\s*"([^"]+)"', body),
        '_KeyName': extract_field(r'KeyName\s*=\s*"([^"]+)"', body),
        '_AllTags': tags,
    }
    return config


def main():
    parser = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument('input', help='Path to the .cs file containing CfnInstance blocks')
    parser.add_argument('-o', '--output', help='Output JSON file (default: stdout)')
    args = parser.parse_args()

    with open(args.input, 'r', encoding='utf-8-sig') as f:
        text = f.read()

    blocks = find_instance_blocks(text)
    if not blocks:
        print(f"No CfnInstance blocks found in {args.input}", file=sys.stderr)
        sys.exit(1)

    result = {}
    for b in blocks:
        cfg = cs_block_to_config(b)
        key = cfg['ServerName'] or b['var_name']
        result[key] = cfg

    output_text = json.dumps(result, indent=2)

    if args.output:
        with open(args.output, 'w') as f:
            f.write(output_text)
        print(f"Wrote {len(blocks)} instance(s) to {args.output}", file=sys.stderr)
    else:
        print(output_text)


if __name__ == '__main__':
    main()
`