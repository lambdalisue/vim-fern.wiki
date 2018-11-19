# Perform `tcd` when `enter` or `leave` only on drawer style

Note that `tcd` perform `lcd` on all windows in the current tabpage.

```vim
function! s:fila_viewer_init() abort
  nmap <buffer><expr> <Plug>(fila-custom-smart-enter) fila#drawer#is_drawer(win_getid())
        \ ? "\<Plug>(fila-action-enter-or-open)\<Plug>(fila-action-tcd)"
        \ : "\<Plug>(fila-action-enter-or-open)"
  nmap <buffer><expr> <Plug>(fila-custom-smart-leave) fila#drawer#is_drawer(win_getid())
        \ ? "\<Plug>(fila-action-leave)\<Plug>(fila-action-tcd)"
        \ : "\<Plug>(fila-action-leave)"

  nmap <buffer><nowait> <Enter> <Plug>(fila-custom-smart-enter)
  nmap <buffer><nowait> <C-m> <Plug>(fila-custom-smart-enter)
  nmap <buffer><nowait> <Backspace> <Plug>(fila-custom-smart-leave)
  nmap <buffer><nowait> <C-h> <Plug>(fila-custom-smart-leave)
endfunction
autocmd User FilaViewerInit call s:fila_viewer_init()
```