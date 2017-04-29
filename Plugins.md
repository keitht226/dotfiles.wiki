Note: \<leader> is defined in the .vimrc file

1. [[Pathogen | # Pathogen]]
2. [[Vim-easymotion | # Vim-easymotion]]
3. [[Nerdtree | # Nerdtree]]
4. [[syntastic | # syntastic]]
5. [[Vim-indent-guides | # Vim-indent-guides]]
6. [[vim-fugitive | # vim-fugitive]]
# Pathogen
* Required to use any plugins
* __Requires Vim version 7.0__

# Vim-easymotion
* __Requires Vim version 7.2__
* <leader>w,b,j,k,l,h will highlight and assign a keybind to the first letter of works in direction giving. Pressing the keybind will jump to that location.

# Nerdtree
* __Requires Vim Version 7.3__
* ctrl + n to toggle the tree
* navigate files with hjkl
* t: open in new tab
* T: open in new tab silently (stays in nerdtree window)
* o: open in prior window if file, open/close directories
* O: recursively open directories
* s: open vsplit      i: open split
* C: change tree root to selected dir
* CWD: change tree root to cwd
* u: move tree up a dir
* I: hidden files

# syntastic
* __Vim 7.0 or higher__
* see vimrc for custom keybinds and configurations
* must include compiler of choice in PATH
    * On windows: right click "my computer" and select "properties"
    * Click advanced tab and then environment variables button.
    * change user settings NOT system path variable
    * click path entry in the TOP box and click edit
    * scroll to the end and add file path to compiler binary

# Vim-indent-guides
* __Vim 7.0 or higher__
* see vimrc for configuration. <leader>ig to toggle

# vim-fugitive
* __Vim 7.0 or higher__
* :Gcommit, :Gstatus, :Gdiff, :Gmove, :Gremove
* [ fugitive source](https://github.com/tpope/vim-fugitive) for more details
* any git command: :Git <command>

# vim-tagbar
* __Vim 7.0 or higher__
* F8 to toggle. 
* must have ctags installed