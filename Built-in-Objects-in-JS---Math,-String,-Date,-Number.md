let result = Math.random() * 40; //Display random numbers between 0 and 40
result = Math.trunc(result); //Display whole numbers between 0 and 40
console.log(result);


let date = new Date().toDateString(); //format: Thu Aug 08 2019
console.log(date)


let greeting = "Heja!";
greeting = greeting.toLowerCase(); //heja!
greeting= greeting.toUpperCase(); //HEJA!
console.log(greeting)

let myNumber = 0/0;
console.log(myNumber); //NAN
let newNumber = 0/0;
console.log(Number.isNaN (newNumber)); // true
