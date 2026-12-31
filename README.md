# Quizly
<img width="1020" height="754" alt="image" src="https://github.com/user-attachments/assets/8cd7a0cc-ab27-4926-9e85-97adbee87405" />

Solve Quizzes with a blazingly fast backend, thats about all.
## Demo
You can try it at https://quizly.faked.my.id/
## Zine Preview
We made a magazine page. You can view it here or download the pdf called Quizly.pdf in the repo.
<img width="1414" height="2000" alt="Quizly" src="https://github.com/user-attachments/assets/815a94fb-fd36-4160-8fde-cbf07b98f6a8" />
## Features
- Multiplayer
- Singleplayer
- Custom Avatars
- JSON Quiz Repository
## Building it yourself
You need vcpkg (from microsoft) and a c++ compiler for the backend. \
Then install nlohmann/json and feel free to compile Quizly. \
Compiling it is different for every compiler, but i personally just opened the SLNX file in Visual Studio 2026 and then used the Compile button at the top of the IDE.
## Adding a Quiz Entry
Go to the extras/repos.json file in the backend and add to the repos file. Here is the format:
```
"ID": {
  "name": "My Quiz",
  "description": "What it is about",
  "img": "/img/myquiz.png",
  "quiz": [
    { "question": "What is 2+2?",
    "answers": ["3", "4"],
    "correct": 2
    }
  ]
}
```
- ID is just what the quiz should be identified as in the site and backend
-  ame is the quiz name
-  description is self explanatory.
- img is the path of th image
- quiz question is the question
- answers includes the answers (maximum 2 to 4)
- correct basically means which of the answers is correct (it starts from 1, not 0 unlike C++ indexes).
