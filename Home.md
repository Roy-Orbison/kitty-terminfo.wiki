## More info

* If your system doesn't keep terminfo files under `/lib/terminfo/`, you can run `infocmp` without arguments and the first line of output should tell you the base dir; e.g. on CentOS, it's probably `/usr/share/terminfo/`.
* For Vim to understand extra key combos inside `tmux`, you may need to add the following to your `.vimrc`:
    
        if match($TERM, 'tmux') != -1
            set <S-Up>=^[[1;2A
            set <S-Down>=^[[1;2B
            set <S-Right>=^[[1;2C
            set <S-Left>=^[[1;2D
            set <C-Right>=^[[1;5C
            set <C-Left>=^[[1;5D
        endif