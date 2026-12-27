# Demo
Sujal
<br>
Dhakad
First  Repo

// agar git ka code VS code mai lana h to use karenge command
git clone <-link->

agar hidden files dekhna h to do method h 
git bash mai use krenge = git -a
powershell mai use krenge = git -force

status dekhne ke liye = git status

status 4 types ke rhte h
1.modified kuch bhi edit kiya h file mai 
2.untracked file jab koi nayi file git ko nahi pta ho 
3.unmodified kuch bhi edit nahi kiya 
4.staged kisi file ko humne add kr diya or commit ke liye ready h to us condition mai staged ata h 


agar humne kuch bhi modified kiya h code mai 
to phle hume add krna pdega fir commit krna pdega 


add krne liye = git add . (isse sari files ek hi baar mai addd ho jayengi)
agar hume particular koi ek folder add krna h to git add <-file name->

commit ke liye = git commit -m "some messege"
-m(means humne jo bhi kuch add kiya h vo kya h usko short mai some messg mai likh do)


sab kuch hone ke baad push kar dete h github pe dalne ke liye 
git push origin main 

mkdir <-file name->se naya folder bana lenge 
cd.. or cd <- filename -> se us folder ko khol lenge 

init command
git init 
agar hume apne code ko sath mai github pe naya remote repo banan chahte h 

git remote add origin <-link-> se yaha ke folder remote se connect ho jayega

git remote -v = check krne ke liye remote ko verify krne ke liye 


git push -u origin main agar likh dete h particular ek folder ke liye to bar baar likhne ki jroorat ni pdegi ek baar simple (git push) likh ke  kaam chal jayega



agar hume branch par navigate karna h to uske liye phle humhe new branch banani pdegi uske baad hi hum navigate kr sakte h 

git branch = branch ko check krne ke liye 
git branch -M main = main branch mai convert krne ke liye 

nayi branch banane ke liye hum use krenge
git checkout -b <-new branch name->

uske baad branch pe navigate krna ke liye 
git checkout <-branch name->

us branch ko delete krne ke liye 
delete bhi tabhi hogi jb hum ussi branch pe nahi ho
git branch -d


agar hum new branch banate h or branch ke andr hi kaam krte h to jb bhi hum branch hata denge to branch ke sath sath jo bhi humne branch ke andr work kiya hoga vo bhi remove ho jata hai

git diff <-branch name->
ye hume dono branch ke beech mai difference batayega

main se merge krne ke liye hum do tareeke karte h 
1. git merge <-branch name->
2. create a pullrequest (PR)

pull request hmare code ko merge to krta h lekin merge krne se phle code ke andr conflicts dekh leta h koi conflicts to nahi uske 
git ke andr PR ko review krta h senior developer to git ke andr se compare and pull request krte h uske baad merge and pull ko confirm merge krte h tb jake main se merge hoti h 

uske baad merge hone ke baad vahi code ko apne vs code mai code laane ke liye hum use krte h 
<<<<<<< HEAD


git pull origin main 
(remote ke changes vscode mai lane ke liye)
(feature git ke sath apne vs code merge ko lane ke liye)


UNDOING CHANGES

git reset <-file name-> (staged changes)
git reset
agar hum kisi bhi cheez ko likh dete h add kr dete h commit nahi krte h 


git reset HEAD~1 (for one commit)
ek stage ya fir ek commit peeche jane ke liye 


git reset <-commit hash->
git reset --hard <-commit hash->


git log se sare previous commit ajayenge
kisi bhi commit ko copy krke us commit pe jane ke liye 
git reset <-link-> use krenge
=======
>>>>>>> 40093f49763fe05d7c27aab4ef238756976ccafe


git pull origin main 
(remote ke changes vscode mai lane ke liye)
(feature git ke sath apne vs code merge ko lane ke liye)


UNDOING CHANGES

git reset <-file name-> (staged changes)
git reset


git reset HEAD~1 (for one commit)


git reset <-commit hash->
git reset --hard <-commit hash->