**Basic Commands**
1. Initialize git
```console
git init
```
2. Create a file add content
```console
echo "# git" >> README.md
```
3. Check the status of files
```console
git status
```
The README.md file should be listed in red color.

4. Add the file to git and check the status
```console
git add README.md
git status
```
The README.md file should be listed in green color. The green color shows that your file is added. 

5. Commit the file with commit message.
```console
git commit -m "first commit"
```
6. Add remote repository
```console
git remote add origin git@github.com:binodrajpandey/git.git
```
7. Push to remote repository
```console
git push origin master
```