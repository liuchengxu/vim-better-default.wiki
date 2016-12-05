Space key is recommended as the leader key. If you prefer another key, replace SPC in the following sections with your own leader key.


### Basic

Key Binding|Mode| Description|
:----:|:----:|:----:
<kbd>SPC q</kbd> |Normal| quit
<kbd>SPC Q</kbd> |Normal| quit-without-saving
<kbd>SPC d</kbd> |Normal| half-page-down
<kbd>SPC u</kbd> |Normal| half-page-up



### Buffer

Key Binding|Mode| Description|
:----:|:----:|:----:
<kbd>SPC b p</kbd> |Normal| previous-buffer
<kbd>SPC b n</kbd> |Normal| next-buffer
<kbd>SPC b f</kbd> |Normal| first-buffer
<kbd>SPC b l</kbd> |Normal| last-buffer
<kbd>SPC b d</kbd> |Normal| delete-buffer
<kbd>SPC b k</kbd> |Normal| kill-buffer
<kbd>SPC [1-9]</kbd> |Normal| switch-to-buffer-[1-9]
<kbd>Ctrl h</kbd>| Command| left
<kbd>Ctrl h</kbd>| Command| left
<kbd>Ctrl h</kbd>| Command| left
        cnoremap <C-j> <Down>
        cnoremap <C-k> <Up>
        cnoremap <C-l> <Right>
        cnoremap <C-a> <Home>
        cnoremap <C-e> <End>
        cnoremap <C-d> <Delete>
 


### Windows

Key Binding|Mode |Description|
:----:|:----:|:----:
<kbd>SPC w d</kbd> |Normal| delete-window
<kbd>SPC w h</kbd> |Normal| window-left
<kbd>SPC w j</kbd> |Normal| window-down
<kbd>SPC w k</kbd> |Normal| window-up
<kbd>SPC w l</kbd> |Normal| window-right
<kbd>SPC w s</kbd> |Normal| split-window-below
<kbd>SPC w -</kbd> |Normal| split-window-below
<kbd>SPC w v</kbd> |Normal| split-window-vertical
<kbd>SPC w \|</kbd> |Normal| split-window-vertical
<kbd>SPC w =</kbd> |Normal| balance-windows
<kbd>SPC w 2</kbd> |Normal| layout-double-columns