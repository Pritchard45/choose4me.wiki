Welcome to the choose4me wiki!
Choose 4 Me    *(difficulty level)

	1.	As a user, I want to be able to sign up for a free account by providing name password and email (2)
	⁃	Using Devise to implement user sign up
	⁃	
	2.	As a user , I want to sign in and out of Choose 4 Me (2)
	⁃	Using Devise and SQLite3 to save Users login information
	⁃	
	3.	As a user, I want to create Categories within Choose 4 Me to give a list of topics (2)
	⁃	Create Model called Categories
	⁃	Create Controller to have user create Categories
	⁃	Has_many Options
	⁃	Has_many Sub-Categories
	⁃	
	4.	As a user, I want options associated with Categories to give a list of choices (2)
	⁃	Belongs_to Categories
	⁃	List of items
	⁃	
	5.	As a user, I want to create Sub-Categories within Choose 4 Me for a more refined choice (2)
	⁃	Belongs_to Categories
	⁃	Sub-Categories are very specific (i.e Italian food)
	⁃	
	6.	As a user, I want specfifc options associated with Sub-Categories for a more refined choice(2)
	⁃	Belongs_to Sub-Categories
	⁃	Specific options to a sub categorey
	⁃	
	7.	As a user, I want a Categorey to choose an option (3)
	⁃	Randomly select an option from a category and display on screen
	⁃	
	8.	 As a user, I want to create, delete and update personal Categories (2)
	⁃	User specific Categories 
	⁃	Users can name the Category and add options to them
	⁃	CRUD
	⁃	
	9.	As a user, I want to associate personal options with personal Categories (2)
	⁃	options controller
	⁃	options model
	⁃	CRUD
	⁃	add options and delete options 
	⁃	
	10.	As a user, I want to invite other user’s to private Categories (3)
	⁃	User model
	⁃	User controller
	⁃	Invite button by email
	⁃	Scope Pundit
	⁃	
	11.	As a user, I want invited users to have the ability to add options (3)
	⁃	scope using Pundit
	⁃	
	12.	As a user, I want to follow Categories created by users (3)
	⁃	Follow button
	⁃	no edit
	⁃	List of Following Categories
	⁃	
	13.	As a user, I want to like and dislike choices made by Choose 4 Me (2)
	⁃	like button
	⁃	dislike button
	⁃	
	14.	As a user, I want Choose 4 Me to remember  options liked and disliked (3)
	⁃	add weight option to not use option if disliked
	⁃	
	15.	As a user, I want to use Google’s Map API to choose options out of local businesses (3)
	⁃	
	16.	As a user, I want to use Google’s Map API to set a maximum distance (3)
	⁃	
	17.	As a user, I want to share my choices on social media (3)
	18.	As a user, I want a whole afternoon planned for me…