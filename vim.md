Vim is one of those tools where **knowing 20–30 commands** makes you **90% productive** as an **MLOps / DevOps engineer**.
Below is a **practical, muscle-memory-oriented Vim cheat sheet** focused on **real work** (configs, logs, scripts).

![Image](https://hamwaves.com/vim.tutorial/images/vim.en.png)

![Image](https://ss64.com/images/vimodes.jpg)

![Image](https://raw.githubusercontent.com/gist/darcyparker/1886716/raw/c1ee7657010278a787c6502b796a6766a40d56aa/vimModeStateDiagram.svg)

---

## 🧠 Vim Modes (MUST understand first)

| Mode    | How to enter | Use                  |
| ------- | ------------ | -------------------- |
| Normal  | `Esc`        | navigation, commands |
| Insert  | `i`          | typing               |
| Visual  | `v`          | select text          |
| Command | `:`          | save, quit, search   |

👉 If Vim “acts weird” → press **`Esc`**

---

## 🚀 1️⃣ Start, Save & Exit (FIRST TO MEMORIZE)

```vim
i        " insert mode
Esc      " back to normal
:w       " save
:q       " quit
:wq      " save & quit
:q!      " quit without saving
ZZ       " save & quit (fast)
```

---

## 🧭 2️⃣ Navigation (USE CONSTANTLY)

```vim
h j k l        " left down up right
w             " next word
b             " previous word
0             " line start
^             " first non-space
$             " line end
gg            " top of file
G             " bottom of file
:n            " go to line n
Ctrl+d        " half page down
Ctrl+u        " half page up
```

---

## ✂️ 3️⃣ Editing Text (MOST USED)

```vim
x        " delete character
dd       " delete line
yy       " copy line
p        " paste below
P        " paste above
u        " undo
Ctrl+r   " redo
```

---

## ✍️ 4️⃣ Insert Shortcuts (SAVES TIME)

```vim
i        " insert before cursor
a        " insert after cursor
o        " new line below
O        " new line above
I        " insert at line start
A        " insert at line end
```

---

## 🔍 5️⃣ Search & Replace (VERY POWERFUL)

### Search

```vim
/text        " search forward
?text        " search backward
n            " next match
N            " previous match
```

### Replace

```vim
:%s/old/new/g        " replace all
:%s/old/new/gc       " replace with confirm
:s/old/new/          " current line
```

---

## 🧰 6️⃣ Visual Mode (Selection)

```vim
v        " select characters
V        " select lines
Ctrl+v  " block select (VERY USEFUL)
```

After selecting:

```vim
y        " copy
d        " delete
>        " indent right
<        " indent left
```

---

## 📄 7️⃣ Working with Files

```vim
:e file.txt     " open file
:w file.txt     " save as
:r file.txt     " insert file content
```

---

## 🧠 8️⃣ Configuration Files (DevOps GOLD)

Comment multiple lines:

```vim
Ctrl+v
select lines
I#       " or //
Esc
```

Indent block:

```vim
V
select lines
>>
```

---

## 🧪 9️⃣ Logs & Large Files (IMPORTANT)

```vim
:set number
:set nonumber
:set nowrap
:set wrap
```

Jump to error line:

```vim
:123
```

---

## 🧠 🔥 1️⃣0️⃣ Advanced but VERY USEFUL

```vim
.        " repeat last command
:%y     " copy entire file
:%d     " delete entire file
:%!jq . " format JSON (if jq installed)
```

---

## 🧯 1️⃣1️⃣ Panic Recovery (VERY IMPORTANT)

```vim
Esc Esc Esc
:q!
```

---

## 🎯 Must-Memorize Set (INTERVIEW + REAL WORK)

```vim
i Esc
:w :q :wq :q!
dd yy p
/text n
:%s/old/new/g
gg G
Ctrl+v
```

---

## 🧠 How DevOps / MLOps REALLY use Vim

* Editing `nginx.conf`
* Fixing `docker-compose.yml`
* Debugging `values.yaml`
* Updating `systemd` services
* Hotfixing scripts on servers

You **don’t need to be a Vim wizard** — just be **fast & calm**.

---

## 🚀 Want next?

I can help you with:

* Vim for **YAML/Kubernetes**
* `.vimrc` minimal config for DevOps
* Vim vs Nano (when to use what)
* Live Vim practice exercises

Tell me what you want 👍
