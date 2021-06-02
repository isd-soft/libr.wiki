
| Endpoint identifier  	|Method   	|   Method	|Message Details|   	
|---	|---	|---	|---	|	
|@PostMapping(value = "/auth/login")  	|POST   	|   login  	|n/a   	        |   	
|@GetMapping(value = "/book-actions/{status}")  	|GET   	|getSubmittedBooks 	|n/a   	        |   	
|@PostMapping(value = "/book-actions/update-status")  	|POST  	|updateStatus 	|n/a    	|   	
|@GetMapping(value = "/book-actions/{status}/book/{id}")  	|GET   	|getInfoByBookId  	|n/a   	        |   	
|@GetMapping(value = "/books/{id}")  	|GET   	|getBookById 	|n/a   	        |   	
|@PutMapping(value = "/books/{id}")  	|PUT  	|updateBook	|n/a    	|   	
|@GetMapping(value = "/books/filtered") 	|GET  	|listBooksWithNotStatusRejected  	|n/a   	        |   	
|@GetMapping(value = "/books) 	|GET   	|getAll 	|n/a   	        |   	
|@DeleteMapping(value = "/books/{id}")  	|DELETE  	|delete 	|n/a    	|   	
|@PostMapping(value = "/books)  	|POST   	|saveBook  	|n/a   	        |   	
|@GetMapping(value = "/books/categories")  	|GET   	|getAllSortedUniqueCategories 	|n/a   	        |   	
|@PostMapping(value = "/book-reaction")  	|POST  	|addReaction	|n/a    	|   	
|@PostMapping(value = "/comments")  	|POST   	|addComment 	|n/a   	        |   	
|@PostMapping(value = "/comment-reaction")  	|POST   	|addReaction 	|n/a   	        |   	
|@GetMapping(value = "/dashboard")  	|GET  	|getStatisticsForDashboard	|n/a    	|   	
|@PostMapping(value = "/emails")  	|POST   	|sendNotification  	|n/a   	        |   	
|@GetMapping(value = "/users/{id}")  	|GET   	|getUserById 	|n/a   	        |   	
|@GetMapping(value = "/users")  	|GET  	|listUser	|n/a    	|   	
|@DeleteMapping(value = "/users/{id}") 	|DELETE  	|delete  	|n/a   	        |   	
|@PutMapping(value = "/users/{id}") 	|PUT   	|updateUser 	|n/a   	        |   	
|@PutMapping(value = "/users/password/{id}")  	|PUT  	|updatePassword 	|n/a    	|   	
|@PostMapping(value = "/users/register") 	|POST   	|createUser  	|n/a   	        |   	
|@PostMapping(value = "/vote")  	|POST   	|addVote 	|n/a   	        |   	

