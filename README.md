# EXPT-6-Simulation-of-Multirate-DSP-using-Decimation-and-Interpolation

# AIM: 

# To perform and verify Multirate-DSP-using-Decimation-and-Interpolation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc;
clear;
close;

n = 0:%pi/50:2*%pi;

x = sin(%pi*n);  // Original signal

M = input('Enter the downsampling factor = ');
L = input('Enter the upsampling factor = ');

// Down Sampling
downsampling_x = x(1:M:length(x));

disp(x,'Input signal x(n) = ');
disp(downsampling_x,'Downsampled Signal = ');

figure(1);

subplot(2,1,1);
plot2d3(1:length(x),x);
xtitle('Original Signal');

subplot(2,1,2);
plot2d3(1:length(downsampling_x),downsampling_x);
xtitle('Downsampled Signal by a factor of M');

// Up Sampling
upsampling_x = [];

for i = 1:length(x)
    upsampling_x(1,L*i) = x(i);
end

disp(x,'Input signal x(n) = ');
disp(upsampling_x,'Upsampled Signal = ');

figure(2);

subplot(2,1,1);
plot2d3(1:length(x),x);
title('Original Signal');

subplot(2,1,2);
plot2d3(1:length(upsampling_x),upsampling_x);
title('Upsampled Signal by a factor of L');


# OUTPUT: 
<img width="702" height="582" alt="image" src="https://github.com/user-attachments/assets/677eaf6d-d99a-4a65-9b07-d7eee850ef8b" />
<img width="736" height="565" alt="image" src="https://github.com/user-attachments/assets/011bb79a-2040-480b-8102-c0cbb06b4d85" />


# RESULT: 
Thus the Multirate-DSP-using-Decimation-and-Interpolation using python was performed and verified.
