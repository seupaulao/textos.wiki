---------------------------------------------------------
------------------RESUMO : Usando Emacs------------------
---------------------------------------------------------

Navegação Básica EMACAS
```
C-x b      - trocar de buffer
C-x b      - criar novo buffer, apos o comando coloque um nome
C-x C-f    - navegar entre os arquivos
C-x C-s    - salvar o buffer atual -> logo salva no filesystem
```

Outros Comandos Básicos: navegação, marcação, buffers, diretórios

```
C-x C-@         pop-global-mark
C-x C-b         ibuffer
C-x C-c         save-buffers-kill-terminal
C-x C-d         list-directory
C-x C-e         eval-last-sexp
C-x TAB         indent-rigidly
C-x C-l         downcase-region
C-x C-u         upcase-region
C-x C-n         set-goal-column
C-x C-o         delete-blank-lines
C-x C-p         mark-page
C-x C-s         save-buffer
C-x C-t         transpose-lines
C-x C-v         find-alternate-file
C-x C-w         write-file
```

Funções

```
M-x function-name                 executa uma função
M-x clojure-mode                  alterna pra o modo clojure-mode
M-x major-mode                    alterna pra o modo major-mode
M-x package-list-packages         mostra quase todos os pacotes disponiveis
M-x package-refresh-contents 
M-x package-install               instala um pacote
```

Edição Básica

```
Keys	Description
C-a     Move to beginning of line.
M-m     Move to first non-whitespace character on the line.
C-e     Move to end of line.
C-f     Move forward one character.
C-b     Move backward one character.
M-f     Move forward one word (I use this a lot).
M-b     Move backward one word (I use this a lot, too).
C-s     Regex search for text in current buffer and move to it. Press C-s again to move to next match.
C-r     Same as C-s, but search in reverse.
M-<     Move to beginning of buffer.
M->     Move to end of buffer.
M-g g   Go to line.
C-x SPC         rectangle-mark-mode

C-spc   criar uma região

M-x replace-string

Keys	Description
C-w     Kill region.
M-w     Copy region to kill ring.
C-y     Yank.
M-y     Cycle through kill ring after yanking.
M-d     Kill word.
C-k     Kill line.

Keys                    Description

Tab                     Indent line.
C-j                     New line and indent, equivalent to enter followed by tab.
M-/	                Hippie expand; cycles through possible expansions of the text before point.
M-\	                Delete all spaces and tabs around point. (I use this one a lot.)
C-h k key-binding	Describe the function bound to the key binding. 
                        To get this to work, you actually perform the key sequence after typing C-h k.
C-h f	                Describe function.
```

Janelas e Frames

```
C-x o           Switch cursor to another window. 
                Try this now to switch between your Clojure file and the REPL.
C-x 1           Delete all other windows, leaving only the current window in the frame. 
                This doesn’t close your buffers, and it won’t cause you to lose any work.
C-x 2           Split frame above and below.
C-x 3           Split frame side by side.
C-x 0           Delete current window.

C-x 4 C-f       find-file-other-window
C-x 4 C-o       display-buffer
C-x 4 0         kill-buffer-and-window
C-x 4 b         switch-to-buffer-other-window
C-x 4 f         find-file-other-window

Use C-x 3 to split the window side by side again.
Use C-x o to switch to the right window.
Use C-x b *cider-repl* to switch to the CIDER buffer in the right window.
```

TABS

```
C-x t C-f       find-file-other-tab
C-x t RET       tab-bar-select-tab-by-name
C-x t 0         tab-close
C-x t 1         tab-close-other
C-x t 2         tab-new
C-x t b         switch-to-buffer-other-tab
C-x t d         dired-other-tab
C-x t f         find-file-other-tab
C-x t m         tab-move
C-x t o         tab-next
C-x t r         tab-rename
```