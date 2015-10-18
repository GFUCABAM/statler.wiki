When you start or finish a coding session, do the following:

0. When starting a coding session, you might want to check for outstanding pull requests on GitHub. Merge them so you aren't modifying old code.
1. Open Git Shell
2. <code>cd &lt;path of your working directory&gt;</code>
3. Make sure you are on your own branch (the current branch is displayed in the prompt)
4. <code>git pull</code>
5. <code>git merge origin/dev</code>
6. If there are conflicts, fix them by editing the files with a text editor
7. <code>git add -A</code>
8. <code>git commit -m "&lt;some commit message&gt;"</code>
9. <code>git push</code>

At any time during these steps, you can use <code>git status</code> to see what's going on with git.

When you finish a feature, make a pull request:

1. Go to https://github.com/GFUCABAM/statler
2. Select your branch from the drop-down
3. Click "Pull request"

If <code>git push</code> gives you a long message starting with <code>warning: push.default is unset</code>, enter <code>git config --global push.default simple</code>.

![img_20151012_213155275](https://cloud.githubusercontent.com/assets/14076787/10445645/28d56d4e-712a-11e5-8e14-22cf361026d1.jpg)

You can make aliases for git commands. Create or modify the text file in your home directory named <code>.gitconfig</code> (no extension). My favorite alias displays a graph of commits. Add
<pre>[alias]
    graph = log --pretty=format:'%w(67,0,10)%Cred%d %Cgreen%an %Creset%s' --graph --all -10 --date-order</pre>
to the <code>.gitconfig</code> file. Now try typing <code>git graph</code> at the prompt.