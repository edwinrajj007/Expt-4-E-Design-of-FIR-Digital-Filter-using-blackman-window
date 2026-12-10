# FIR-FILTER-DESIGN
# EXP 4 E: 
Design-of-FIR-Digital-Filter-using-Blackman-Window

# AIM :  
To perform Design-of-LOWPASS FIR-Digital-Filter-using-Blackman-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB.

# PROGRAM:
clc ; close ; M=input('Enter the Odd Filter Length ='); Wc=input('Enter the Digital Cut off frequency ='); alpha= (M -1)/2 // Center Value for n = 1:M if (n ==alpha+1) hd(n) = Wc/ %pi ; else hd(n) = sin(Wc *((n -1)-alpha)) /(((n -1)-alpha)*%pi); end end // Blackman Window for n = 1:M W(n) = 0.42-(0.5*cos((2*%pi*(n-1))/(M-1)))+(0.08*cos((4*%pi*(n-1))/(M-1))); end //Windowing filter coefficients h = hd.*W; disp(h,'Filter Coefficients are') [hzm,fr]= frmag (h,256) ; subplot(2 ,1 ,1) plot(2*fr, hzm) xlabel( ' Normalized Digital Frequency w'); ylabel( 'Magnitude '); title( ' Frequency Response of FIR LPF using Blackman Window ') hzm_dB = 20* log10 (hzm); subplot (2 ,1 ,2); plot(2*fr , hzm_dB); xlabel( ' Normalized Digital Frequency W' ); ylabel( 'Magnitude in dB'); title('Frequency Response of FIR LPF using Blackman Window'); 

# OUTPUT :
<img width="762" height="662" alt="image" src="https://github.com/user-attachments/assets/d9bee5b5-19de-4153-b087-fcf2b73138a0" />

# RESULT :


Thus design of low pass FIR digital filter using-Blackman-Window waveforms were plotted and output was verified.

