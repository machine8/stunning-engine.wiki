addgrp() {
  local g="$1" n="$2"
  grep -qE "^${g}:.*[:,]${n}(,|$)" /etc/group || \
  sed -i -E "/^${g}:/ { /:$/! s/\$/,${n}/; /:$/ s/\$/${n}/ }" /etc/group
}