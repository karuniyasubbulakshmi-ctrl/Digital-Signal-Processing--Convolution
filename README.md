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
clc; % clear screen
clear all; % clear all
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
title('impulse response');

% x[n] = {2,3,-5,7,9,11}  h[n] = {3,4,5,-1,5}

% LINEAR CONVOLUTION
z=conv2(x,y);

n1=a+b:1:length(z)+a+b-1;

figure(3);
stem(n1,z);
xlabel('time');
ylabel('amplitude');
title('linear convolution');

## OUTPUT:
<img width="1912" height="1078" alt="Screenshot 2026-11-24 094007" src="https://github.com/user-attachments/assets/ed93b886-d35d-4acc-b94e-dea3dbcb79ec" />
<img width="1910" height="1077" alt="Screenshot 2026-11-24 094023" src="https://github.com/user-attachments/assets/671fc598-1126-4ccd-97eb-0218de686947" />
<img width="1897" height="1078" alt="Screenshot 2026-11-24 093434" src="https://github.com/user-attachments/assets/75987cac-25e3-4d4a-92c6-40167ce8d40c" />


## RESULT:
<img width="1600" height="576" alt="image" src="https://github.com/user-attachments/assets/ce747e49-501a-4ea9-969e-a6d34d2948e4" />

