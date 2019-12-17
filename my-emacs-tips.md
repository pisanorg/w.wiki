## My Emacs Tips

Some tips and hints on using Emacs. They work for me, but some functions will depend on your configuration.

There is lots of good tutorials on Emacs. This is not a tutorial, but my personal collection of useful stuff.

```
;;; no spaces please
(setq-default indent-tabs-mode nil)

(defun csslab ()
  "open files in CSS Lab using M-x csslab"
  (interactive)
  (find-file "/ssh:pisan@csslab3.uwb.edu:"))

(defun remove-control-m ()
  "Do not show ^M in files containing mixed UNIX and DOS line endings."
  (interactive)
  (setq buffer-display-table (make-display-table))
  (aset buffer-display-table ?\^M []))

;; show file path in frame title
(setq-default frame-title-format "%b (%f)")

```
