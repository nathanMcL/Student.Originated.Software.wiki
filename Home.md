## NMac Dev Diary


## Rust soo..o far, <br>

## 4/9/2024 
```Cargo build``` has errors. Need to work through the errors. This version is missing local Vscode dependencies.<br>

To create the file locally ```Cargo new tictactoe``` , then the additational rust dependencies will get generated within the file structure.<br> 


4/15/2024

What I like about Rust is that when you start a new project with the following command in the WSL terminal: 
```
cargo new project-01
```
'cargo' being Rust's project manager.<br>
'new' means to build the directory.<br>
'project-01' is the name of the project we want to build.<br>
Rust builds a working directory based on the name you give it. The directory offers the .toml, .lock, and
src directory with the ```project-01.rs```<br> file. <br>

![Screenshot (502)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/76b489db-524c-4a2b-8c75-31c2ebc63308)



## 4/15/2024
### TicTacToe!
Messed mine ups! Started fresh. Typed out a working copy form the class repo. Was able to build and run. 



## 04/23/2024
### Rustlings...
I cloned the rustlings git repo through my WSL terminal. While using VS code, none of the <br> 
```rustlings run exercisename.rs``` or``` rustc exercisename.rs``` followed by ```./exercisename.rs```commands worked.<br>
I recieve a rustlings command not found...<br>

next I ran this command ``` cargo install --path . ```<br>
While still in my Windows VS code environment, through the WSL Ubuntu terminal...<br>

it appears I was able to set up the Rustlings Git repository.
```
⚠️  Compiling of exercises/00_intro/intro2.rs failed! Please try again. Here's the output:
error: cannot find macro `printline` in this scope
  --> exercises/00_intro/intro2.rs:11:5
   |
11 |     printline!("Hello there!")
   |     ^^^^^^^^^ help: a macro with a similar name exists: `println`
  --> /rustc/25ef9e3d85d934b27d9dada2f9dd52b1dc63bb04/library/std/src/macros.rs:138:1
   |
   = note: similarly named macro `println` defined here

error: aborting due to 1 previous error
```
This let me know that ```rustlings verify```'s path was set and the ```rustlings``` commands should work now.<br>


## 04/28/2024
Continuing to work through the Rustlings exercises. <br>
![Screenshot (519)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/def6ac4f-9afd-42ea-8f2b-653e9057a63d)

## 4/29/2024
### TicTacToe

Started modifying the game. I am trying to use the logic that the Ai uses to determine how to block me and provide an instance where the player can request assistance and the Ai will ```suggest``` a move. This, I think, I will be calling the ```find_best_moves``` and comparing with ```find_threating_moves```, also I will have to create some other logic...<br>

## 4/30/2024
### TicTacToe

Once the player makes their first move, the Ai moves. On the player's next turn, an option becomes available named ```suggest```, the player can enter for assitance. The ```suggest``` option will provide the player a move choice the player can choose.<br>
my video got deleted...uhh! 👎 
[![asciicast](https://asciinema.org/a/g9RbKBlzT4GLnxvwZky7gRW7V.svg)](https://asciinema.org/a/g9RbKBlzT4GLnxvwZky7gRW7V)


## 05/06/2024

### City Addresses

Work in progress<br>
### Step 1:
Iterate over the addresses HashMap and print them out.<br>

Verify that your address generator works by <br>

### Print size of HashMap
In your main function, print out the size of the addresses, the number of Streets, and the number of Avenues. Why is this consistent with the city you randomly created on that run?<br>

![Screenshot (539)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/307ad7d8-e735-4efc-a7cb-3499da9a29b5)

## 05/07/2024
### Rustlings progress
![Screenshot (540)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/501666a2-7531-4895-accc-765b9a1c53d1)

## 05/20/2024
### Rustlings progress
![Screenshot (559)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/395da4fe-ec3e-4730-83e4-f5f64b673495)
![Screenshot (560)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/7e6ca465-abf9-46e5-91be-9ae8140960a7)

## 05/20/22024

### Conway's Game of Life

Rust toolchain:<br>


` curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh `
- Source the environement file:
 
` . "/workspace/.cargo/env" `

```
rustup --version
rustc --version
cargo --version

```
next:<br>

` curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh `


next:<br>

` cargo install cargo-generate `

next:<br>

` npm install npm@latest -g `

Clone the Project:<br>

` cargo generate --git https://github.com/rustwasm/wasm-pack-template `

The new project name will be:<br>


`wasm-game-of-life`



Next,
- Navigate into `wasm-game-of-life`

Enter this command:

` wasm-pack build `

### Putting it into a Web Page<br>
To take this wasm-game-of-life package and use it on a Web page run this command:<br>

` npm init wasm-app www `

error: npm error could not determine executable to run

try:

`nvm install 14`<br>
Next:<br>
`nvm use 14`<br>
Next:<br>
`nvm alias default 14`<br>

then:<br>
```
node -v
npm -v

```
Now try the command again,

` npm init wasm-app www `

Navigate into the new `www` directory.<br>

enter:
` npm install `

### Next,
Modify wasm-game-of-life/www/index.js to import wasm-game-of-life instead of the hello-wasm-pack package.<br>

then:<br>
`npm install` again.

### Serving Locally<br>

`npm run start`

Once I click to open in the browser I receive the following:<br>

" Invalid Host header "

- To resolve the  "Invalid Host Header" message.<br>

- Open the webpack.config.js file and find the devServer configuration. Modify it to include disableHostCheck: true. The configuration might look like this: 

```
module.exports = {
  // other configuration options...
  devServer: {
    // other devServer options...
    disableHostCheck: true,  // add this line
    host: '0.0.0.0',  // you can also add this line to allow access from any IP address
  }
};

```
## Important:
Anytime you make changes and want them reflected on http://localhost:8080/, just re-run the wasm-pack build command within the wasm-game-of-life directory. <br>
![Screenshot (592)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/58a3dd72-3446-4a42-b881-378c64662d30)



## 06/03/2024

Rustlings progress

![Screenshot (590)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/9eaf23c1-327c-4dec-bb66-eb60f94cf702)


