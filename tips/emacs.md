# My Emacs Configuration

[Main Index](../README.md) | [Tips Index](README.md)

This page holds my various `Emacs` related stuff that I wish to preserve between OS installations.

## Current `.emacs`

My current `.emacs`, which holds the `Emacs` packages I install, configuration and customisations.

```elisp
;; set up paths to my own stuff
(add-to-list 'load-path "~/.emacs.d/site-lisp/buffer-move")

(require 'buffer-move)
(global-set-key (kbd "<C-S-up>")    'buf-move-up)
(global-set-key (kbd "<C-S-down>")  'buf-move-down)
(global-set-key (kbd "<C-S-left>")  'buf-move-left)
(global-set-key (kbd "<C-S-right>") 'buf-move-right)

;; switch windows with shift-arrows instead of "C-x o"
(windmove-default-keybindings)

(require 'undo-tree)
(require 'uniquify)
(require 'projectile)
(require 'tree-sitter)
(require 'tree-sitter-langs)
(require 'yaml-mode)

;; enable tree-sitter for all supported major modes:
(global-tree-sitter-mode)
;; use tree-sitter-hl-mode
(add-hook 'tree-sitter-after-on-hook #'tree-sitter-hl-mode)

;; which-key will show you options for partially completed keybindings
;; It's extremely useful for packages with many keybindings like Projectile.
(use-package which-key
  :ensure t
  :config
  (which-key-mode +1))

;; Recommended keymap prefix on Windows/Linux
(define-key projectile-mode-map (kbd "C-c p") 'projectile-command-map)
(projectile-mode +1)

;;; ibuffer
(global-set-key (kbd "C-x C-b") 'ibuffer)
(setq ibuffer-saved-filter-groups
      (quote (("default"
               ("markdown" (or
                            (name . "\\.md")
                            ))))))

(add-hook 'ibuffer-hook
          (lambda ()
            (ibuffer-vc-set-filter-groups-by-vc-root)
            (unless (eq ibuffer-sorting-mode 'alphabetic)
              (ibuffer-do-sort-by-alphabetic))))

;; don't truncate lines in magit
(defun untruncate-lines ()
  (setq truncate-lines nil))
(add-hook 'magit-mode-hook 'untruncate-lines) ;; also works for `magit-diff-mode`

;; fix copying to the Windows Clipboard
(setq select-active-regions nil)
(setq select-enable-clipboard 't)
(setq select-enable-primary nil)
(setq interprogram-cut-function #'gui-select-text)

;;; -*- lexical-binding: t -*-
(custom-set-variables
 ;; custom-set-variables was added by Custom.
 ;; If you edit it by hand, you could mess it up, so be careful.
 ;; Your init file should contain only one such instance.
 ;; If there is more than one, they won't work right.
 '(auto-save-default t)
 '(column-number-mode t)
 '(confirm-kill-emacs 'y-or-n-p)
 '(custom-enabled-themes '(wombat))
 '(desktop-save-mode t)
 '(fido-mode t)
 '(global-auto-revert-mode t)
 '(package-archives
   '(("gnu" . "https://elpa.gnu.org/packages/")
     ("nongnu" . "https://elpa.nongnu.org/nongnu/")
     ("melpa" . "https://melpa.org/packages/")))
 '(package-selected-packages
   '(ibuffer-vc magit markdown-mode projectile tree-sitter
        tree-sitter-langs undo-tree yaml-mode ztree))
 '(show-trailing-whitespace t)
 '(size-indication-mode t)
 '(tool-bar-mode nil))
(custom-set-faces
 ;; custom-set-faces was added by Custom.
 ;; If you edit it by hand, you could mess it up, so be careful.
 ;; Your init file should contain only one such instance.
 ;; If there is more than one, they won't work right.
 '(default ((t (:family "Ubuntu Sans Mono" :foundry "DAMA" :slant normal :weight medium :height 98 :width normal)))))
```
