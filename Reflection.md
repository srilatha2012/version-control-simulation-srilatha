The steps I took to create and manage branches
1. Created a new repository on GitHub (version-control-simulation-srilatha)
2. Cloned the remote repository locally
3. added initial project file 
     -created index.html file 
     -staged
     -commited the base file to main branch
5. created feature/header branch to add header section, modified index.html file, staged,  and commited
6. swiched back to main branch
7. creaed feature/footer branch to add footer section, updated the index.html file, staged and commited 
8. switched back to main
9. merted both feature branches in to main locally
     - merge conflict occured, i resolved it manually
10. once the merging done successfully, I have staged index.html and commited
11. pushed final index.html file to GitHub


How I handled the merge conflict.
1. Started the merge into main:
2. First, merged header section changes from feature/header to main branch
      -successfully merged feature/header branch changes to main branch - no conflicts while merging 
3. when merging header/footer branch changes to main. there are conflicts occured 
     -   Reviwed the conflict marker lines
     -   in the body section of index.html file, i opted  "Accept Both Changes" 
      -  in the script section - this is  common for both header and footer section scripts. resolved the conflicts manually
4. removed all marker lines
5. saved the file and staged
6. Completed the merge by commiting 
7. verified the merge was successful
8. pushed the updated main branch to GitHub

