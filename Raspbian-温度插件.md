```shell
function _bashrc.x-prompt-2.05-raspi-temp {
  _pret=(2 "")
  BASHRCX_VARS['temp']=`'vcgencmd' measure_temp \
    | 'awk' -F"[=']" '{print $2}'`
  _pret[1]="\\[${BASHRCX_COLORS['default']}\\]"
  _pret[1]="${_pret[1]}t\\[${Cred}\\]${BASHRCX_VARS['temp']}"
}
```