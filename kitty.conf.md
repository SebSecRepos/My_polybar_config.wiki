``` bash

enabled_layouts Horizontal,Vertical,Grid,Tall,Stack,Fat

enable_audio_bell no

include color.ini

font_family HackNerdFont
font_size 14

disable_ligatures never
# url_color #61afef

url_style curly



map f1 copy_to_buffer a
map f2 paste_from_buffer a
map f3 copy_to_buffer b
map f4 paste_from_buffer b

cursor_shape beam
cursor_beam_thickness 1.8

mouse_hide_wait 3.0
detect_urls yes

repaint_delay 10
input_delay 3
sync_to_monitor yes

tab_bar_style powerline

map ctrl+shift+enter new_window_with_cwd
map ctrl+shift+t new_tab_with_cwd

window_padding_width 20
map ctrl+shift+enter new_window_with_cwd
map ctrl+shift+t new_tab_with_cwd
background_opacity 0.6

shell zsh

include current-theme.conf


# BEGIN_KITTY_THEME
# Default
include current-theme.conf
# END_KITTY_THEME
```