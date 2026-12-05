# CRUD Update Booklist

## Student Information
- Name: Dennis Franks Jr.
- Course: SDC360
- University: ECPI University
- Assignment: Performance Assessment - CRUD Update

## Project Overview

This project extends the existing MEAN stack Booklist application by implementing the Update functionality of CRUD operations. Users can select an existing book, modify its information, and save the updated record to the MongoDB database.

## Technologies Used

- MongoDB
- Express.js
- Angular
- Node.js
- TypeScript
- Bootstrap
- Visual Studio Code
- GitHub

## Update Functionality

An Edit button was added to each book in the Books List. When selected, the application retrieves the existing book information and displays it in an editable form.

The following six fields can be updated:

- ISBN
- Title
- Author
- Description
- Published Year
- Publisher

After selecting Update Book, the application saves the modified information to MongoDB and returns the user to the Books List.

## Testing and Results

The Update functionality was successfully tested by modifying all six fields of an existing book. The application retained the original book ID and displayed the updated information without creating a duplicate record.

The updated book was reopened after refreshing the application to verify that all six changes were retained in the database.

## Screenshots

### Screenshot 1 - Books List Before Update
![Before Update](Screenshot1_Before_Update.png)

### Screenshot 2 - Original Book Information
![Original Book](Screenshot2_Edit_Book_Original.png)

### Screenshot 3 - Modified Book Information
![Modified Book](Screenshot3_Edit_Book_Modified.png)

### Screenshot 4 - Books List After Update
![After Update](Screenshot4_Books_List_After_Update.png)

### Screenshot 5 - Verified Updated Information
![Verified Update](Screenshot5_Verified_Update.png)

## Conclusion

The Update operation was successfully implemented and tested. The application now supports creating, reading, updating, and deleting book records using the MEAN stack.
