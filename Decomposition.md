# # # Project Overview
# Prerequisites
# # Step 1: Guess a word
----------------
In this step, you’ll build a very basic word-guessing game. The game won’t look good, and the feedback from the game will be hard to parse. Still, the building blocks for your Wordle clone will be in place.

- Get User Information With input()
- Use Loops to Avoid Repetitive Code
- Check Letters With Sets
# # Step 2: Use a Word List
----------------
In this step, you won’t change the functionality of your game. Still, you’ll make it more fun and replayable by adding a word list. So far, the secret word’s always been the same.

- Create a Word List Manually
- Choose a Random Word From a Word List
- Convert a Text Into a List of Words
# # Step 3: Organize Your Code With Functions
----------------
So far, you’ve written your game as a script. It’s essentially a list of commands that run one after the other. While this is great for getting started quickly and for testing out a simple prototype of your game, these kinds of programs don’t scale well. As your program grows in complexity, you’ll want to group your code into functions that you can [reuse](https://realpython.com/defining-your-own-python-function/#abstraction-and-reusability).

At the end of this step, the game will still look the same for your users. But the underlying code will be easier to extend and build out later.

- Set Up Your Main Loop
- Create Supporting Functions
- Test Your Code
# # Step 4: Style Your Game With Rich
----------------
In the last step, you laid the groundwork for bigger changes. Now it’s time to improve the user experience of your game dramatically. You’ll use [Rich](https://realpython.com/python-rich-package/), a library for adding color and style to text in the terminal.

- Get to Know the Rich Console Printer
- Keep Track of Previous Guesses and Color Them
- Wrap Up the Game in Style
# # Step 5: Add Validation and User Feedback
----------------
In the previous step, you added Rich and rewrote your game to use color for a better presentation. Next, you’ll build on this work to also show a few warnings if your users do something wrong.

- Make Sure the Word List Isn’t Empty
- Think About Which Words to Accept
- Validate the Words That the User Guesses
# # Step 6: Clean Up the Game and Your Code
----------------
In step 5, you improved the user experience by adding some messages that help the user if they do anything wrong. In this final step, you’ll add one more feature that can help the users, namely a list of all the letters and their status.

- Use Constants to Name Your Concepts
- Add an Overview of Used Letters
- Exit the Game Cleanly
# # Conclusion
----------------
Congratulations! You’ve built a feature-rich Wordle clone that you can play with yourself and share with all your friends—at least the ones who know how to run Python programs in the terminal.

Along the way, you’ve gotten familiar with Rich and learned how to use the library to add color and style to your terminal applications.

- Have a good strategy for iteratively creating a command-line application
- Use Rich’s console to create an attractive user interface in the terminal
- Read and validate user input
- Work with data represented in strings, lists, and dictionaries
- Work with data stored in text files
# # Next Steps
----------------
While your Wordle clone already has the most important features in place, there are many ways in which you can change or improve the project. You’ve already noted some of these in the tutorial:

- Only allow guesses from a list of valid words: This will make the game extra challenging because you can’t just throw some letters together to check if they appear in the secret word. To implement this, you need a comprehensive word list.

- Create a topical Wordle clone: The word list that you’ve downloaded in this tutorial is based on the words in the tutorial itself. It might be more interesting to create a word list based on a theme that interests you. Maybe you can create a list of programming terms, people’s names, or Shakespearean plays.

- Add a splash screen: A splash—or intro—screen is a nice way to prepare your user for what they’re in for. To make your application easier to use, you can also add some in-game instructions—for example, to explain the aim of the game and what the different colors represent.























