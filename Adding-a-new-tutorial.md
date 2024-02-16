1. Create a Markdown file for the lesson in src/assets/articles/tutorials/
2. Add an entry to the index variable in the [IndexService](src/app/common/services/index-service.ts). Make sure to place it in the appropiate place, since the position will be used to determine the next and previous article buttons at the bottom
3. Update the index.md file to link the Index's link with the route defined. 
4. You might need to stop and start angular's server to be able to load the markdown file in the website.
5. You can access the tutorial in the website with the route defined in the IndexEntry (localhost:4200/article/ROUTE) or by navigating with the next & previous buttons.
6. Write the tutorial, you can reload the page to see the changes being displayed.