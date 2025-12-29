-- For installing

	-- For version 

		git --version

	-- For configuring our acc in to lap 

		git config --global user.name "user_name"
		git config --global user.email "user_email"

	--For unconfiguring details

		git config --global --unset user.name
		git config --global --unset user.email
	
--For initializing 

	git init

--For tracking files in folder

	git status

--For adding files //Stage files to include in commit.

	git add filename.extension // for particular file
	git add . // for adding all files

--For commiting the files //Save changes to project history.

	git commit -m "any message u can pass in double codes"

--For creating repository

	open github 
	click new repository

-> For every git repository there will be main branch or master branch for that

	git branch -M main

--For adding remote 
	
	Why do we add a remote?

	When you work locally on your computer, your changes stay only on your machine.

	To share your code with others, or to back it up online, you push your commits to a remote repository.

	Adding a remote links your local repo to a remote one.

	
	git remote add origin your origin here 

-- For pushing 
	
	git push -u origin main

-> commiting means storing into local repository pushing means storing in online repository

