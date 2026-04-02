# forEach()
Run a function for each element

const number =[
1,2,3
];
number.forEach (n=> console.log(n*4));

# map()
Transform each element to a new array

const number = [1,2,3];
const double = number.map(n => n*2);
console.log (double);

# filter()
return elements that run a condition

const number = [1,2,3,4,5,];
const even = number.filter(n => n % 2 === 0);
console.log(even);

# find()
Finding the first elements that matches a condition
c
onst number = [0,1,2,3,4,5,6,7,8,9];
const find = number.find(n => n > 2);
console.log(find);

# indexOf()
Finding an elements position based on a value

const number = [10,20,30,40,50];
const position = number.indexOf(50);
console.log(position);