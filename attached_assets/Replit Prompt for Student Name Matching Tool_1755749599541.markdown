# Replit Prompt: Student Face-Name Matching Web Tool

Create a simple, client-side web application using HTML, CSS, and JavaScript (vanilla JS, no frameworks) on Replit. The tool helps teachers match student photos with their names, especially at the start of a term, and does not store any data on the server. Below are the detailed requirements:

## Requirements:
1. **Client-Side Only**: The tool must run entirely in the browser, with no server-side storage or backend processing. Emphasize this with a clear notice on the webpage (e.g., "All data stays in your browser. Nothing is saved on a server.").
2. **Purpose**: The tool assists teachers in memorizing student names by matching their photos to their names through a simple game.
3. **Photo Import**:
   - Allow users to import up to 35 student photos via drag-and-drop or file input.
   - Use the file names of the uploaded photos as the initial student names (e.g., "John_Doe.jpg" becomes "John Doe").
   - After import, display a list of uploaded photos with their corresponding names.
   - Allow users to edit each student's name directly in the list (e.g., via an editable text field or inline editing).
   - Provide a "Confirm List" button to finalize the list of students and names.
4. **Matching Game**:
   - After confirming the list, display a "Start Game" button.
   - The game should present a random student photo and prompt the user to select the correct name from a set of options (e.g., 4 multiple-choice names, including the correct one).
   - Provide feedback on correct/incorrect answers (e.g., "Correct!" or "Try again!").
   - Keep track of the score (e.g., number of correct matches) and display it.
   - Allow the user to continue until all students have been matched at least once, then show a final score and an option to restart.
5. **User Interface**:
   - Create a clean, simple UI with clear instructions.
   - Use basic CSS for styling (e.g., flexbox or grid for layout, readable fonts, and a professional look suitable for teachers).
   - Ensure the drag-and-drop area is clearly marked and supports multiple file uploads.
   - Display thumbnails of uploaded photos in the list for easy verification.
   - Include a progress indicator for the game (e.g., "Question 1 of 35").
6. **Technical Details**:
   - Use vanilla JavaScript for all functionality (no external libraries or frameworks).
   - Store uploaded photos and names in memory (e.g., using a JavaScript array or object) during the session.
   - Handle image uploads using the File API and display images using data URLs or temporary URLs created via `URL.createObjectURL`.
   - Ensure compatibility with common image formats (e.g., JPEG, PNG).
   - Validate that no more than 35 photos are uploaded and provide a user-friendly error message if exceeded.
   - Optimize performance for smooth drag-and-drop and game interactions.
7. **Additional Considerations**:
   - Add basic error handling (e.g., invalid file types, duplicate file names).
   - Ensure the tool is responsive and works on desktop browsers.
   - Include a "Reset" button to clear all uploaded photos and start over.
   - Keep the game simple but engaging, with minimal complexity to suit Replit's environment.

## Deliverables:
- A single `index.html` file containing HTML, inline CSS (in a `<style>` tag), and inline JavaScript (in a `<script>` tag).
- Ensure the code runs directly in Replit's web environment without external dependencies.
- Provide comments in the code to explain key functionality (e.g., drag-and-drop handling, game logic).
- Test the tool to confirm it meets all requirements, especially the client-side restriction and the 35-photo limit.

## Notes:
- Prioritize simplicity and usability for teachers who may not be tech-savvy.
- The tool should feel intuitive, with clear prompts and feedback at each step (e.g., "Upload photos here," "Edit names below," "Start the game!").
- The game should be lightweight to run efficiently in Replit's browser-based environment.