# Contribution
How to contribute to the development of the ToDo & Co application ?
  
## Step 1 : Installation  
  
* Clone the project in your local server environment with the command:  
``  
git clone https://github.com/Vincent-gv/Projet8-TodoList.git  
``  
* Run  
`` composer install  
``  at the root of the folder to install the dependencies.  
* Create a local database:  
``  
php bin/console doctrine:database:create  
``  
* Update environment variables in .env file of the project and run Doctrine to load SQL tables:  
``  
php bin/console doctrine:schema:create  
``  
* Load fixtures into the database:  
``  
php bin/console doctrine:fixtures:load  
``  
* Start Symfony server:  
``  
symfony server:start  
``  
 
## Step 2 : Create a new feature  
- Create an issue on your project board.  
- Create a branch associated to your issue with the command :
 ``git checkout –b branch-name  
    git push -u origin branch-name``  
  
## Step 3 : Make your modifications and commit  
- Make your modifications. 
- Add your modified files to the index:
 ``git add name_of_file_to_add``
- Prepare your commit to push it:
 ``git commit –m "some text about your modifications"``  
  
  
## Step 4 : Pull request  
- Before submitting your changes to GitHub, see if all your changes are saved on Git:
``git status``
- Push the code to your GitHub account:
``git push origin branch-name``  
  
  
## Step 5 : Run the tests  
- Check that your code does not break the application. To verify, run PHPUnit:
``  
php bin/console doctrine:fixtures:load && php bin/phpunit  
``  
- If the tests contain errors, please correct them before commit.  
  
## Step 6 : Merge request  
- Go to your Github account on the repository page.  
- A notification indicates the receipt of the branch, click on the "Compare & pull request" button to create a pull request.  
- Complete the form, briefly explaining the changes made.  
- Validate the pull request.  
- Answer any questions.  
 - If everything is good, merge pull request and delete your development branch.  
If not, repeat from Step 3.  

 ## Learn more about Git
See the official documentation to learn more about Git:
- [Official Git documentation](https://git-scm.com/doc)  
- [GitHub documentation](https://help.github.com/en/github/using-git).  
  