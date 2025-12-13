This is a mega Project on backend from Chai aur Code

Follow the steps:
 1) npm init - It creates package.json
 2) Create Readme.md
 3) Git push: [git init, git status, git add ., git commit -m "", git branch -M main, git remote add         origin ...., git push -u origin main]
 4) Create folder: "public" & inside that another folder "temp" : Git says that i store only files but not   empty folders, so i am not pushing "public" and "temp"
 5) So to avoid that we make one new file inside "temp" called .gitkeep (which is usually kept empty) and  this is how we can push now in Git
 6) Now we create ".gitignore" (not to be pushed in Git) && we keep all the private and sensitive things inside this file.
    In market we have ".gitignore generators" also, open this and Write "Node" and create. You will copy entire code and paste it in .gitignore
 7) Create ".env"  file
 8) Create one folder "src"
 9) Everything will be inside "src" -> Create "app.js", "constants.js", "index.js" 
    To create files with command at once use: touch app.js constants.js index.js
 10) Edit type: "common.js" or "module.js"
 11) "npm i nodemon": It keeps an watch and helps to restart the server on its own. 
     "It has 2 dependency: Dependency and devDependency (This is used in development only not in production)
     Main Dependency: npm i nodemon
     Dev dependency: npm install --save-dev nodemon / npm i -D nodemon
 12) Go to package.json and edit 
      "scripts": {
            "start": "node src/index.js"   // npm run start / npm start
            "dev": "node --watch src/index.js"   // npm run dev
            "dev": "nodemon src/index.js"  // npm run dev

      }
13)  git push once again all the folders.
14)  Write "ls" to check all files (ls src / ls / ls public/temp)
15)  Create cd src [mkdir controllers, db, models, middlewares, routes, utils]
16)  Its optional: "npm i -D prettier": this will display the text uniformily when we work in larege team or  groups. 
When we install prettier then we have to make some seperate files: ".prettierrc" and then add come content which you wish.
17)  Lastly add ".prettierignore" [The files where we do not want to implement prettier effects]     