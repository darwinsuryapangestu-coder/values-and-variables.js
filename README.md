# Values and Variables in JavaScript
Simple JavaScript example for learning values & variables like let, const, var, and basic operators

## 📂 Coding Structure

const now = 2037;
const ageDarwin = now - 1989;
const ageAbigail = now - 2019;
console.log(ageDarwin, ageAbigail);

console.log(ageDarwin * 2, ageDarwin / 10, 2 ** 5);
// 2**5  means 2 to the power of 5 = 2 * 2 * 2 * 2 * 2

const firstName = 'Darwin';
const lastName = 'Pangestu';
console.log(firstName + ' ' + lastName);

// Assignment operators
let x = 10 + 5; // 15
x += 10; // x = x + 10 = 25
x *= 4; // x = x * 4 = 100
x++; // x = x + 1
x--;
x--;
console.log(x);

const now = 2037;
const ageDarwin = 2037 - 1989;
const ageAbigail = 2037 - 2019;
console.log(now - 1989 > now - 2019);

let x, y;
x = y = 25 - 10 - 5;
console.log(x, y);

const averageAge = (ageDarwin + ageAbigail) / 2;
console.log(ageDarwin, ageAbigail, averageAge);

## Notes
Personal learning project
// Comparison operators
console.log(ageDarwin > ageAbigail); // >, <, >=, <=
console.log(ageAbigail >= 17);
