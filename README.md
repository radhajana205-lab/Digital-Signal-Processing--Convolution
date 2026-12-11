# Digital-Signal-Processing--Convolution
## Aim:
                  To perform linear convolution using MAT LAB.
## Software Required:
MAT LAB R2012
## Algorithm:
Step 1: Open mat lab. Write the program.

Step 2: Read the first input sequence.

Step 3: Read the second impulse sequence.

Step 4: Plot the input sequences with x-label and y-label with suitable title. 

Step 5: Perform convolution for both the sequences using conv2() function.
  
Step 6: Plot the sequence with x-label and y-label with suitable title

Step 7: Terminate the program.

## PROGRAM: 
% R.JANARTHANI 212225050017

clc; % clear screen

clear all; % clear screen

close all; % close all figure windows

% INPUT SEQUENCE

a=input('enter the starting x(n)');

x=input('enter the x(n) sequence');

n=a:1:length(x)+a-1;

figure(1);

stem(n,x);

xlabel('time');

ylabel('amplitude');

title('input sequence');

% IMPULSE SEQUENCE

b=input('enter the starting h(n)');

y=input('enter the h(n) sequence');

m=b:1:length(y)+b-1;

figure(2);

stem(m,y);

xlabel('time');

ylabel('amplitude');

title('impulse response')

% LINEAR CONVOLUTION

z=conv2(x,y);

n1=a+b:1:length (z)+a+b-1;

figure(3);

stem(n1,z);

xlabel('time');

ylabel('amplitude');

title('linear convolution');

## OUTPUT:
## INPUT SEQUENCE:
<img width="692" height="616" alt="image" src="https://github.com/user-attachments/assets/278a2733-09c5-4366-97ad-e7eca9c47196" />

## IMPULSE RESPONSE:
<img width="701" height="627" alt="image" src="https://github.com/user-attachments/assets/b18fdbeb-07d9-4566-9917-6e162d39619d" />

## LINEAR CONVOLUTION:
<img width="691" height="617" alt="image" src="https://github.com/user-attachments/assets/21fe6f93-883c-4e38-90ba-44f61bbd3bee" />

## RESULT:
<img width="1590" height="648" alt="image" src="https://github.com/user-attachments/assets/5e8892ac-05e0-4c9a-b7e3-d67d1edb59d5" />


