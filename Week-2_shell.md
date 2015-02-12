## Note

I apologize for the bulk of this shell output. Asciinema used to capture the
shell and play it over time failed when uploading, so I was forced to use the
tmux session output. 

## Session

```
[1] benjica@gunter>
~
[1] benjica@gunter>
~
[1] benjica@gunter>                               ~
[1] benjica@gunter> cd /tmp
~
benjica@gunter> mkdir wee2_test
/tmp
benjica@gunter> cd wee2_test
/tmp
benjica@gunter> man git init
/tmp/wee2_test
benjica@gunter> man git init
/tmp/wee2_test
benjica@gunter> git init
/tmp/wee2_test
Initialized empty Git repository in /tmp/wee2_test/.git/
benjica@gunter> ls -lah
/tmp/wee2_test
total 0
drwxr-xr-x  3 benjica benjica  60 Feb  5 11:19 .
drwxrwxrwt 23 root    root    540 Feb  5 11:17 ..
drwxr-xr-x  7 benjica benjica 200 Feb  5 11:19 .git
benjica@gunter> cd .git
/tmp/wee2_test
benjica@gunter> ls
/tmp/wee2_test/.git
branches  config  description  HEAD  hooks  info  objects  refs
benjica@gunter> ls -lah
/tmp/wee2_test/.git
total 12K
drwxr-xr-x 7 benjica benjica 200 Feb  5 11:19 .
drwxr-xr-x 3 benjica benjica  60 Feb  5 11:19 ..
drwxr-xr-x 2 benjica benjica  40 Feb  5 11:19 branches
-rw-r--r-- 1 benjica benjica  92 Feb  5 11:19 config
-rw-r--r-- 1 benjica benjica  73 Feb  5 11:19 description
-rw-r--r-- 1 benjica benjica  23 Feb  5 11:19 HEAD
drwxr-xr-x 2 benjica benjica 220 Feb  5 11:19 hooks
drwxr-xr-x 2 benjica benjica  60 Feb  5 11:19 info
drwxr-xr-x 4 benjica benjica  80 Feb  5 11:19 objects
drwxr-xr-x 4 benjica benjica  80 Feb  5 11:19 refs
benjica@gunter> cd ..
/tmp/wee2_test/.git
benjica@gunter> asciinema rec
/tmp/wee2_test
~ Asciicast recording started.
~ Hit Ctrl-D or type "exit" to finish.
benjica@gunter> man git status
/tmp/wee2_test
benjica@gunter> git status
/tmp/wee2_test
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)
benjica@gunter> touch a
/tmp/wee2_test
benjica@gunter> touch b
/tmp/wee2_test
benjica@gunter> touch c
/tmp/wee2_test
benjica@gunter> ls -lah
/tmp/wee2_test
total 0
drwxr-xr-x  3 benjica benjica 120 Feb  5 11:27 .
drwxrwxrwt 23 root    root    540 Feb  5 11:17 ..
-rw-r--r--  1 benjica benjica   0 Feb  5 11:27 a
-rw-r--r--  1 benjica benjica   0 Feb  5 11:27 b
-rw-r--r--  1 benjica benjica   0 Feb  5 11:27 c
drwxr-xr-x  7 benjica benjica 200 Feb  5 11:27 .git
benjica@gunter> git status
/tmp/wee2_test
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        a
        b
        c

nothing added to commit but untracked files present (use "git add" to track)
benjica@gunter> git add a
/tmp/wee2_test
benjica@gunter> git status
/tmp/wee2_test
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   a

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        b
        c

benjica@gunter> touch d
/tmp/wee2_test
benjica@gunter> git add b c
/tmp/wee2_test
benjica@gunter> git status
/tmp/wee2_test
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   a
        new file:   b
        new file:   c

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        d

benjica@gunter> echo "d" >> .gitignore
/tmp/wee2_test
benjica@gunter> git status
/tmp/wee2_test
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   a
        new file:   b
        new file:   c

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        .gitignore

benjica@gunter> git add .gitignore
/tmp/wee2_test
benjica@gunter> clear
/tmp/wee2_test

benjica@gunter> git status
/tmp/wee2_test
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   .gitignore
        new file:   a
        new file:   b
        new file:   c

benjica@gunter> man git commit
/tmp/wee2_test
benjica@gunter> git commit
/tmp/wee2_test
[master (root-commit) f81dbf2] Initial Commit
 4 files changed, 1 insertion(+)
 create mode 100644 .gitignore
 create mode 100644 a
 create mode 100644 b
 create mode 100644 c
benjica@gunter> git status
/tmp/wee2_test
On branch master
nothing to commit, working directory clean
benjica@gunter> ls -lah
/tmp/wee2_test
total 4.0K
drwxr-xr-x  3 benjica benjica 160 Feb  5 11:30 .
drwxrwxrwt 23 root    root    540 Feb  5 11:35 ..
-rw-r--r--  1 benjica benjica   0 Feb  5 11:27 a
-rw-r--r--  1 benjica benjica   0 Feb  5 11:27 b
-rw-r--r--  1 benjica benjica   0 Feb  5 11:27 c
-rw-r--r--  1 benjica benjica   0 Feb  5 11:29 d
drwxr-xr-x  8 benjica benjica 260 Feb  5 11:36 .git
-rw-r--r--  1 benjica benjica   2 Feb  5 11:30 .gitignore
benjica@gunter> vim a
/tmp/wee2_test
benjica@gunter> git status
/tmp/wee2_test
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   a

no changes added to commit (use "git add" and/or "git commit -a")
benjica@gunter> git diff
/tmp/wee2_test
d iff --git a/a b/a
 index e69de29..d4749da 100644
--- a/a
+++ b/a
@@ -0,0 +1,3 @@
+def sum ( a, b )
+       return a + b
+end
benjica@gunter> git commit
/tmp/wee2_test
On branch master
Changes not staged for commit:
        modified:   a

no changes added to commit
[1] benjica@gunter> git add a
/tmp/wee2_test
benjica@gunter> git commit
/tmp/wee2_test
[master 9c8a5de] Defined Sum
 1 file changed, 3 insertions(+)
benjica@gunter> git status
/tmp/wee2_test
On branch master
nothing to commit, working directory clean
benjica@gunter> vim a
/tmp/wee2_test
benjica@gunter> git status
/tmp/wee2_test
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   a

no changes added to commit (use "git add" and/or "git commit -a")
benjica@gunter> git diff
/tmp/wee2_test
diff --git a/a b/a
index d4749da..f409f3c 100644
--- a/a
+++ b/a
@@ -1,3 +1,11 @@
+def difference( a, b)
+       return a - b
+end
+
 def sum ( a, b )
        return a + b
 end
+
+def division(a,b)
+       return a / b
+end
benjica@gunter> git add -p a
/tmp/wee2_test
diff --git a/a b/a
index d4749da..f409f3c 100644
--- a/a
+++ b/a
@@ -1,3 +1,11 @@
+def difference( a, b)
+       return a - b
+end
+
 def sum ( a, b )
        return a + b
 end
+
+def division(a,b)
+       return a / b
+end
Stage this hunk [y,n,q,a,d,/,s,e,?]? ?
y - stage this hunk
n - do not stage this hunk
q - quit; do not stage this hunk or any of the remaining ones
a - stage this hunk and all later hunks in the file
d - do not stage this hunk or any of the later hunks in the file
g - select a hunk to go to
/ - search for a hunk matching the given regex
j - leave this hunk undecided, see next undecided hunk
J - leave this hunk undecided, see next hunk
k - leave this hunk undecided, see previous undecided hunk
K - leave this hunk undecided, see previous hunk
s - split the current hunk into smaller hunks
e - manually edit the current hunk
? - print help
@@ -1,3 +1,11 @@
+def difference( a, b)
+       return a - b
+end
+
 def sum ( a, b )
        return a + b
 end
+
+def division(a,b)
+       return a / b
+end
Stage this hunk [y,n,q,a,d,/,s,e,?]? s
Split into 2 hunks.
@@ -1,3 +1,7 @@
+def difference( a, b)
+       return a - b
+end
+
 def sum ( a, b )
        return a + b
 end
Stage this hunk [y,n,q,a,d,/,j,J,g,e,?]? y
@@ -1,3 +5,7 @@
 def sum ( a, b )
        return a + b
 end
+
+def division(a,b)
+       return a / b
+end
Stage this hunk [y,n,q,a,d,/,K,g,e,?]? n

benjica@gunter> git status
/tmp/wee2_test
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        modified:   a

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   a

benjica@gunter> git diff
/tmp/wee2_test
diff --git a/a b/a
index bee49b9..f409f3c 100644
--- a/a
+++ b/a
@@ -5,3 +5,7 @@ end
 def sum ( a, b )
        return a + b
 end
+
+def division(a,b)
+       return a / b
+end
benjica@gunter> git diff --cached
/tmp/wee2_test
diff --git a/a b/a
index d4749da..bee49b9 100644
--- a/a
+++ b/a
@@ -1,3 +1,7 @@
+def difference( a, b)
+       return a - b
+end
+
 def sum ( a, b )
        return a + b
 end
benjica@gunter> git log
/tmp/wee2_test
commit 9c8a5de61a5f3ffca4cd72d80cdb2edea956e1b7
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:41:34 2015 -0700

    Defined Sum

    Added a new function for summing

commit f81dbf2dceb80acc8ebed135e175796cbfb64064
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:33:39 2015 -0700

    Initial Commit

    This our first commit!
benjica@gunter> git diff HEAD..f81dbf2
/tmp/wee2_test
diff --git a/a b/a
index d4749da..e69de29 100644
--- a/a
+++ b/a
@@ -1,3 +0,0 @@
-def sum ( a, b )
-       return a + b
-end
benjica@gunter> git status
/tmp/wee2_test
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        modified:   a

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   a

benjica@gunter> git commit
/tmp/wee2_test
[master c74f068] Add Difference
 1 file changed, 4 insertions(+)
benjica@gunter> git add a
/tmp/wee2_test
benjica@gunter> git commit --message="Added divsion"
/tmp/wee2_test
[master 44d716b] Added divsion
 1 file changed, 4 insertions(+)
benjica@gunter> vim a
/tmp/wee2_test
benjica@gunter> git status
/tmp/wee2_test
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   a

no changes added to commit (use "git add" and/or "git commit -a")
benjica@gunter> git diff
/tmp/wee2_test
diff --git a/a b/a
index f409f3c..d7cd593 100644
--- a/a
+++ b/a
@@ -7,5 +7,5 @@ def sum ( a, b )
 end

 def division(a,b)
-       return a / b
+       return a * b
 end
benjica@gunter> git checkout -- a
/tmp/wee2_test
benjica@gunter> git diff
/tmp/wee2_test
benjica@gunter> vim a
/tmp/wee2_test


Press ENTER or type command to continue
benjica@gunter> ls
/tmp/wee2_test
a  b  c  d
benjica@gunter> vim a
/tmp/wee2_test
benjica@gunter> vim b
/tmp/wee2_test
benjica@gunter> git diff
/tmp/wee2_test
diff --git a/a b/a
index f409f3c..d7cd593 100644
--- a/a
+++ b/a
@@ -7,5 +7,5 @@ def sum ( a, b )
 end

 def division(a,b)
-       return a / b
+       return a * b
 end
diff --git a/b b/b
index e69de29..2fa5162 100644
--- a/b
+++ b/b
@@ -0,0 +1,3 @@
+def say_hello
+       print hello
+end
benjica@gunter> git checkout HEAD
/tmp/wee2_test
M       a
M       b
benjica@gunter> git status
/tmp/wee2_test
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   a
        modified:   b

no changes added to commit (use "git add" and/or "git commit -a")
benjica@gunter> git reset --hard HEAD
/tmp/wee2_test
HEAD is now at 44d716b Added divsion
benjica@gunter> git log
/tmp/wee2_test
commit 44d716b5f24ae5868e8a0d9e1f60dbc348775147
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:49:34 2015 -0700

    Added divsion

commit c74f068a0ce6fa31ad59eb3809bad03caa94958c
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:48:49 2015 -0700

    Add Difference

    Substraction

commit 9c8a5de61a5f3ffca4cd72d80cdb2edea956e1b7
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:41:34 2015 -0700

    Defined Sum

    Added a new function for summing

commit f81dbf2dceb80acc8ebed135e175796cbfb64064
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:33:39 2015 -0700

    Initial Commit
benjica@gunter> git log --graph
/tmp/wee2_test
* commit 44d716b5f24ae5868e8a0d9e1f60dbc348775147
| Author: Benjamin Campbell <benji@benjica.com>
| Date:   Thu Feb 5 11:49:34 2015 -0700
|
|     Added divsion
|
* commit c74f068a0ce6fa31ad59eb3809bad03caa94958c
| Author: Benjamin Campbell <benji@benjica.com>
| Date:   Thu Feb 5 11:48:49 2015 -0700
|
|     Add Difference
|
|     Substraction
|
* commit 9c8a5de61a5f3ffca4cd72d80cdb2edea956e1b7
| Author: Benjamin Campbell <benji@benjica.com>
| Date:   Thu Feb 5 11:41:34 2015 -0700
|
|     Defined Sum
|
|     Added a new function for summing
|
* commit f81dbf2dceb80acc8ebed135e175796cbfb64064
  Author: Benjamin Campbell <benji@benjica.com>
  Date:   Thu Feb 5 11:33:39 2015 -0700

      Initial Commit
benjica@gunter> git log -v
/tmp/wee2_test
commit 44d716b5f24ae5868e8a0d9e1f60dbc348775147
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:49:34 2015 -0700

    Added divsion

commit c74f068a0ce6fa31ad59eb3809bad03caa94958c
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:48:49 2015 -0700

    Add Difference

    Substraction

commit 9c8a5de61a5f3ffca4cd72d80cdb2edea956e1b7
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:41:34 2015 -0700

    Defined Sum

    Added a new function for summing

commit f81dbf2dceb80acc8ebed135e175796cbfb64064
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:33:39 2015 -0700

    Initial Commit
benjica@gunter> git log -p
/tmp/wee2_test
commit 44d716b5f24ae5868e8a0d9e1f60dbc348775147
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:49:34 2015 -0700

    Added divsion

diff --git a/a b/a
index bee49b9..f409f3c 100644
--- a/a
+++ b/a
@@ -5,3 +5,7 @@ end
 def sum ( a, b )
        return a + b
 end
+
+def division(a,b)
+       return a / b
+end

commit c74f068a0ce6fa31ad59eb3809bad03caa94958c
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:48:49 2015 -0700

    Add Difference

    Substraction

benjica@gunter> git log --pretty=oneline
/tmp/wee2_test
44d716b5f24ae5868e8a0d9e1f60dbc348775147 Added divsion
c74f068a0ce6fa31ad59eb3809bad03caa94958c Add Difference
9c8a5de61a5f3ffca4cd72d80cdb2edea956e1b7 Defined Sum
f81dbf2dceb80acc8ebed135e175796cbfb64064 Initial Commit
benjica@gunter> git log 44d716..9c8a5de
/tmp/wee2_test
benjica@gunter> git log 9c8a5de..44d716
/tmp/wee2_test
commit 44d716b5f24ae5868e8a0d9e1f60dbc348775147
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:49:34 2015 -0700

    Added divsion

commit c74f068a0ce6fa31ad59eb3809bad03caa94958c
Author: Benjamin Campbell <benji@benjica.com>
Date:   Thu Feb 5 11:48:49 2015 -0700

    Add Difference

    Substraction
benjica@gunter> asciinema stop
/tmp/wee2_test
usage: asciinema [-h] [-v] <command> [command-options]

Record and share your terminal sessions, the right way.

Commands:
   rec            Record terminal session
   auth           Assign local API token to asciinema.org account

Options:
   -h, --help     Display help message
   -v, --version  Display version information

   Run "asciinema <command> -h" to see the options available for the given
command.
[1] benjica@gunter> exit
/tmp/wee2_test
~ Asciicast recording finished.
~ Press <Enter> to upload, <Ctrl-C> to cancel.

Error: Connection failed (Post https://asciinema.org/api/asciicasts: dial tcp:
i/o timeout)
```
