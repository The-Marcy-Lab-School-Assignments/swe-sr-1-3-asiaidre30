# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

## findIndex() vs indexOf() ##
**indexOf()** looks for a specific value in an array and returns the first index where the exact value appears. it uses strict equality (===). And you can only search for a value, not logic. And if it doesnt find the value its looking for it return -1. 
 ```js
 const nums = [4, 7, 9, 7];

nums.indexOf(7); // (first time 7 appears.)
nums.indexOf(10); // -1 (not found)
```

## when I'd use it ##
- when I already know the exact value im looking for.
- when I dont need any conditions just a straight value match.
- sime check: "Does this array contain X"


**findIndex()** is more flexible. Instead of searching for a value, it lets you search using a function, most likely you own condition. And it uses callback function, returns the first index where that condition is true. And also returns -1 if nothing mathces.

```js
const nums = [4, 7, 9, 14];

nums.findIndex(num => num > 10);
// 3 ( first number greater than 10 is 14 at index 3)

nums.findIndex(num => num % 2 === 0);
// 0 (first even number is 4.)
```
## When I'd use it
- when i need to search based on a rule. 
- when the item isnt something simple such as "find the number 7".
-More complex checks (is it big?,small? or like a certain object property.)



