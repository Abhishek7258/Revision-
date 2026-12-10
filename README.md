# Revision-
Just basic Revision of js 
var colour="pink";
let height=30;
let islikePizza=true;
console.log("Hi My favorate colour is "+colour + "and my height is " +height +"and i do" + islikePizza)

function sum (a,b){
    return(a+b)
    
}

let a="Abhi",b="Bhai";
console.log("sum is as : " + sum(a,b));

function canVote(age){
    if(age>=18){
        return "can Vote";
    }
    else{
        return "can not vote "
    }
}
console.log(canVote(19))

function oddEven(num){
    if(num%2==0){
        return num + " is even"
    }
    else{
        return num + " is odd"
    }
}

console.log(oddEven(21))

Write a function called sum that finds the sum from 1 to a number

function sum(number){
    let sum=0;
for (let i=1;i<=number;i++){
    sum=sum+i;
}
return sum;
}
console.log("sum of number is "+ sum(10));

function greet(user){
    return "Hi "+user.name + " your age is "+user.age;
}
let user={
    name:"Abhishek",
    age:20
}
console.log(greet(user))

function greet(user){
    let vote=null;
    if(user.age>=18){
       vote= "can vote"
    }
    else{
        vote="can not vote"
    }
 if(user.gender=="male"){
    return "Hi Mr "+user.name +" your age is "+user.age +" you  "+vote; 
 }
 else if(user.gender=="female"){
    return "Hi Mrs "+user.name +" your age is "+user.age +" you  "+vote;
 }
 else{
    return "Hi other "+user.name +" your age is "+user.age +" you  "+vote;
 }
}
let user1={
    name:"abhishek",
    age:20,
    gender:"male",
};
let user2={
    name:"wifey",
    age:15,
    gender:"female",
}
console.log(greet(user2))

function sumArray(arr){
return arr.filter((num)=>{
    return num%2==0;
});
}
let arr=[1,2,3,4,5,6,7,56]
console.log(sumArray(arr))

function userObj(userArray){
return userArray.filter((user)=>{
    return user.age>19
})
}
let userArray=[
    {
        name:"Abhishek",
        age:20
    },
    {
        name:"mohan",
        age:17
    },
    {
        name:"gita",
        age:34
    },
    {
        name:"sita",
        age:32
    }
]
console.log(userObj(userArray))

