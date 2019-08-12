I cant say i've ever read anything like these articles. I really had to stop, think and then re-read them a few times. You would think, using just common sense, that so many of these topics covered would be obvious.

The old saying that time is money was really reflected in the article about making $1000/hr., combined with the articles on how to think like a programmer and break down problems more efficiently really stood out to me. 
Take for example: In 301 i struggled with problem solving and found myself hammering away late into the night, trying to find a solution. It drove me nuts. I always felt busy and like I couldn't focus on what I was doing, because I was just DOING. When one solution didn't work, id try a different one, and then a different one, and so on and so on.
Breaking down the solution, working it out logically, with pseudo-code and really trying hard to understand what exactly I was needing to do would have helped me move along much better, and make me feel significantly more valuable. Not only just to myself, but to future employers. 

simple problem and breakdown:
Given an array [1, 2, 3, 4], how can I find the sum of its elements? Simple enough...
1. its an array of numbers. I know im going to have to loop through it somehow to add everything -- cool.
2. its an array, and I know some array methods that I could use to add them, while looping.

const arr = [1, 2, 3, 4];

const addNums = (arr) => arr.reduce((acc, val) => acc + val);_ // pass arr into the function and use reduce on it to iterate through the array, saving each value as it goes. Then simply add them and call the function
addNums(arr);

