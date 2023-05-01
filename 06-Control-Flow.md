Usually the statements execute one after another however using control flow statements we can control which statements to execute, how many times etc.
## If
If the condition is `true ` then the if block gets executed.
<pre>
let flag=true;
if(flag){
console.log('condition met')
}
</pre>
If we put flag = false then the if block will not be executed.
## If Else
If the condition satisfies then it will execute the statement within the if block else the statement from else block. 
<pre>
let age=29;

if(age>30)
{
    console.log('age is greater than 30');
}

else
{
    console.log('age is less than 30');
}
</pre>

## Nested If Else
We can put condition inside another condition using nested if else.
<pre>
let name='biswajit';
let salary= 300;

if(name == 'biswajit')
{
    if(salary == 300)
    {
        console.log('Biswajit salary is 300');
    }

    else
    {
        console.log('Biswajit salary is not 300');
    }
}
else
{
    console.log('You are not Biswajit');
}
</pre>

## For Loop
This will execute statement(s) multiple times. Loops have three parts - initialize counter, condition check and counter increment. First it will initialize the counter like i=0 then it will check the condition i<5 then it goes to the loop body and executes the statement, then it increments the counter and checks the condition. the process continues until the condition fails.

<pre>
for (let i=0; i<5; i++)
{
    console.log("\n i = "+i);
}
</pre>

## While Loop
<pre>
let j=0;

while(j<5)
{
    console.log('\n j='+j);
    j++;
}
</pre>

## Do while Loop
This is same as while loop however the only difference is first time, it enters to the loop without checking the condition and from second iteration onwards it checks the condition.

<pre>
let k=5;

do
{
  console.log('\n K='+k);
  k++;

} while(k<5);

</pre>

## Switch Case
When we have multiple possible conditions to check using the If-Else will be cumbersome. The effective approach would be to use switch case.

<pre>
let day="monday";

switch(day)
{
    case "monday": console.log('Today is Monday');
                   break;

    case "tuesday": console.log('Today is Tuesday');
                   break; 

    default: console.log('Invalid input');        
}
</pre>

<pre>
let input=1;

switch(input)
{
    case 1: console.log('Switch is on');
            break;

    case 0: console.log('Switch is off');
            break;        
}
</pre>

<pre>
switch(new Date().getDay()){
    case 4: console.log('Thursday');
              break;
    default: console.log("I don't know");          
}
</pre>

## Continue
The continue statement terminates the execution of the current iteration. It continues with the next iteration of the loop. In the example below it's going to print only 5 because everytime the if condition is satisfied it will break the current iteration and move to the next iteration of the loop.
<pre>
let number = 0;
while(number < 5){
    number++;

    if(number < 5){
        continue;
    }
    console.log(number)
}
</pre>