
# Digital-Signal-Processing--FIR-BAND-STOP-FILTER-DESIGN
## AIM:
To generate design of Band Stop FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the Band Stop filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
```

clc;
clear all;
close all;

Wc1 = input('Enter the value of Wc1 = ');
Wc2 = input('Enter the value of Wc2 = ');
N = input('Enter the value of N = ');

alpha = (N-1)/2;
n = 0:N-1;
m = n-alpha;

% Band Stop Filter Coefficients
hd = (sin(Wc1*m)+sin(pi*m)-sin(Wc2*m))./(pi*m);
hd(alpha+1) = 1+(Wc1-Wc2)/pi;

% Hanning Window Sequence
wh = 0.5-0.5*cos((2*pi*n)/(N-1));

% Windowed Filter Coefficients
hn = hd.*wh;

% Magnitude Spectrum
w = 0:0.01:pi;
h = freqz(hn,1,w);

plot(w/pi,abs(h));
xlabel('Normalized Frequency');
ylabel('Magnitude');
title('Magnitude Spectrum of BSF using Hanning Window');
grid on;

disp('Ideal Filter Coefficients hd = ');
disp(hd);

disp('Hanning Window wh = ');
disp(wh);

disp('Final Filter Coefficients hn = ');
disp(hn);

```
## OUTPUT:
<img width="562" height="506" alt="dsp_exp_6" src="https://github.com/user-attachments/assets/2e305b2a-4f35-450e-a25b-94d7e49dd5a7" />

## RESULT:
<img width="1156" height="867" alt="WhatsApp Image 2026-12-19 at 11 11 48 AM (1)" src="https://github.com/user-attachments/assets/05cec87d-6454-4d6d-9ebb-cdc23191661e" />
