Overview

Calcium Imaging In Vivo Analysis of Visually-Evoked Responses in Zebrafish Tectum

Ruthazer Lab

By: Niklas Brake
 
Contents
Introduction	3
Theoretical Overview	4
Basic Probability	4
Histograms	5
Continuous Distributions	6
Biology	7
Statistical Tests	9
Population Distributions	11
How to interpret these	12
Pipeline Overview	14
Stimulus Types Overview	14
Parameter Overview	17
Execution Overview	17
Notes and Troubleshooting	18
Data Analysis	19
Notes and Troubleshooting	19
Analysed Data File Overview	20
Analysed (Folder) .mat	20
Sampled.mat	21
Working with the Data (with Practical Examples)	22
Making Graphs	22
Spatial Frequency Stimulus Information	29
Making Videos	30
Exporting Data to Excel	31


 
Introduction 

In 2016-2017, the following code was written for the purpose of showing visual stimulation to larval zebrafish (6 dpf) with nuclear-targeted GCAMP and analysing cellular responses by processing images collected by 2-photon microscopy.

https://github.com/RuthazerLab/Stimulus-Presentation-and-Analysis

If you need to know what a function does, most of them have a help function. Type help functionName and it will give you a brief description of what it does and how to use it.

This is an outline of the analysis pipeline including a description of the output files, an example of how to work with the analysed data.


There are different scales of analysis here.

	Pixels
	Measurements done by the microscope
	Cell
	Cells are drawn and pixel values conflated
	ΔF\/F_0 and Z-Scores are calculated
	Regression lines and thresholds are taken
	Tectal
	Distribution of different cell properties are created
	Properties such as mean, deviations, thresholds, etc. are calculated
	Fish*
	Distribution of tectal properties are compared
* We can also pool all the cells from each fish into one and analyze them as one big “tectum,” however due to the relatively large variation between fish, this is probably unwise.
	Experimental Groups
	Fish distributions of LPS and Control groups are compared


We’re still trying to define exactly what properties we want to look at for each cell. So far we’ve defined things such as the average Selectivity Index, X-Intercept and Slope for Direction, Spatial Frequency, and Brightness respectively.


 
Theoretical Overview

Basic Probability

An “experiment” in probability is a procedure that has a well-defined set of outcomes. Each of these outcomes have a certain probability of happening, and the probability of all possible outcomes sum to one. A probability of 1 is equivalent to something having a 100% chance of happening.

For example, an experiment could be flipping a coin. The possible outcomes are that it comes up heads or tails, each being assigned a probability of 0.5. The probability of the two outcomes sum to 1 (obviously because the coin has to land on something.)

To extend this idea, an experiment could be flipping a coin 4 times. Now there are many more than two possible outcomes; in fact, there are 16.
	
Flip 1	Flip 2	Flip 3	Flip 4
H	H	H	H
H	H	H	T
H	H	T	H
H	H	T	T
H	T	H	H
H	T	H	T
H	T	T	H
H	T	T	T
T	H	H	H
T	H	H	T
T	H	T	H
T	H	T	T
T	T	H	H
T	T	H	T
T	T	T	H
T	T	T	T

Each of these outcomes have the same probability of occurring, hence 1/16. We can also see this another way. Each flip’s outcome as a 0.5 probability of happening (either heads or tails) so each four-flip outcome has a probability 0.5 x 0.5 x 0.5 x 0.5 = 0.0625 = 1/16.

Since every outcome has the same probability of happening, this is called a Uniform Distribution.

Instead of looking at the exact ordering of heads or tails, another experiment could be to flip a coin 4 times and count the number of heads that turn up. 

Since we know every possible outcome (and each outcome has the same probability,) calculating the probability of 2 heads occurring is as simple as counting the number of outcomes in the table that contains 2 heads, and dividing by 16. We can see this is equal to 6/16: HHTT, HTHT, HTTH, THTH, TTHH, THHT are all combinations that lead to 2 heads. We can do this 0, 1, 3, and 4 heads appearing. We get the following probabilities (shown in a bar graph)

 

This is called a Binomial Distribution. It has a fancy equation so you don’t have to count things: 
P({x=k})=(n¦k) (1-p)^(n-k)∙p^k
If you were to plug in 0, 1, 2, 3, 4 in for k and set p=1/2 and n=4, you would get the values in the bar graph.

Histograms

So far, we’ve known the exact probability of each event occurring, because we know the probability of heads or tails. But a priori we don’t know how often to expect a certain event to happen. You don’t know what the probability is of selecting a woman at random and finding they’re 60 inches tall. This is why we collect data. We select a bunch of people, measure their height, and record the data. The goal is to get something like this:

 
http://www.usablestats.com/lessons/normal
According to the data, someone selected around 600 women. Turns out about 22 of them were 60 inches tall. So in your sample, 22/600 = 3.6% of women were 60 inches tall. Now the important question, is it reasonable to say having selected a woman at random, there is a 3.6% chance that they are 60 inches tall? Well, this depends on how representative of the entire population of women our sample was. 

Continuous Distributions

Let’s take a brief tangent. On the above chart you’ll notice there are bars and a smooth line. It is clear from the bar graph that the measurements were rounded to the nearest inch. There is a bar for 60-61 inches, 61-62 inches, etc. But of course people’s actual heights aren’t a conveniently round number. Indeed there are an infinite number of possible heights between 60 inches and 61 inches, you just need to measure with enough accuracy. This raises two problems.

Firstly, smooth means that for any two heights there is a height in between them, whether it’s 61 being between 60 and 62 or 60.00000001 between 60.00000000 and 60.00000002. As such our histograms will only ever be an approximation to an “ideal” distribution, because our accuracy will always be restricted.

Secondly, recall our “Uniform Distribution” from before. If instead of discrete events (like coin tosses), we were randomly pulling a number between 0 and 1 (an interval we purchased from the magical infinite number line store), what does it mean to say the probability of pulling a 0.6? As we said, there are an infinite number of outcomes on a continuous scale, so each number has a probability of 1\/∞, which, spoiler alert, is equal to 0. This gets into something called Measure Theory, and unless you want to do a degree in math (and who in their right minds would want to do that?) you’re not going to learn it. So let’s skip over all the nit and grit and jump to the conclusion: when talking about continuous distribution, you need to talk in terms of a range of numbers. Each number may have a probability of 0, but since all numbers have equal weight, the probability of your number being between 0 and 0.5 is ½, the probability of your number being between 0.55 and 0.65 is 1/10, and so on. 

In conclusion, continuous distributions don’t really help us because we can’t actually have the accuracy that they promised us. However, as a mathematical tool for doing statistics, they are important abstractions, which we’ll see in in the section after the next. 
 
Biology

Sadly we don’t care about human heights. If we did, our experiments would be a lot easier! We care about the activity of cells. We go in to this with the following:

Model: when a cell is active, more photons hit the photoreceptors and the pixels that represent the cell’s nucleus are brighter

Question: how bright is this cell when we show it an image? (Indirectly, how active is the cell)

Our interpretation is that the brighter the cell, the more active the cell was, the more the cell was responsive to the image. As far as I know, the exact connection between cell spiking and GCaMP fluorescent is not known. To quote Pologruto, Yasuda, and Svoboda (2004), “ interpreting [Genetically encoded Ca2+ indicator (CECI)] fluorescence in terms of neural activity and cytoplasmic-free Ca2+ concentration ([Ca2+]) is complicated by the nonlinear interactions between Ca2+ binding and GECI fluorescence.” For now, our definition of cell activity pixel brightness is probably the best we can do, but it is probably also sufficient for detecting significant differences between two different response types.



 

Above is some data. The first thing to acknowledge is that every “Stimulus Type” is a different experiment. We have a sample size of 10 for each stimulus type to try and answer the question “how responsive was this cell to this stimulus.” The “Correlation Coefficient” is just the average ΔF\/F_0 post stimulus (our measure of how bright the cell was when we show it an image.)

Clearly, each measurements are different, even within a single experiment. Our data is noisy unfortunately. Presumably from two sources. 

The actual photodetectors are going to pick up random photons, which is the speckling in our images. This means we have an underlying signal which is altered in a random manner by these random photons.

The number of random photons that hit during our measurement follows its own distribution called a Poisson Distribution. There is some unknown average number of photons that increases the brightness of the cell a certain amount. During one measurement, maybe two random photons hit our photodetector, a second time maybe it was 5. But over all our measurements, these average out to some average number of photons, so by average our measurements together we have our average signal + average added photon brightness. 

 

The second source of noise is from the cell itself. Firstly, there can be activity independent of our stimuli, or even random firing. Secondly, the cells clearly don’t respond the same way to the same stimulus. In red are the 5 seconds after the presentations of H4.

 
But we assume that on average, the cell responds an average way. That is, by averaging enough responses together we get the cell’s “average response.”

If we assume there is the same amount of noise in each experiment, and we assume there is no signal during our blank stimulus presentation, subtracting the average activity during our control from the average activity during stimulation reveals the actual response of the cell.

But what does this number truly mean? If a cell responds to a control with an average response of 0.15 and to H1 with an average response of 0.1, do we really believe the cell responded 0.05 less than control during visual stimulation? This brings us to confidences, and statistical tests.

Statistical Tests

Given two distributions, are they different? This is the fundamental quest of science! Okay enough drama. (P.S. don’t worry too much about understanding the mechanics in this section)

Suppose our cell has an average response to control of 0.15 and an average response to H1 of 0.1. There difference is 0.05, but if we look at the variation in the cell’s response, we see that the standard deviation of the cell’s responses to the control is 0.13 and for H1 it’s 0.08. Intuitively, given the deviation in the cells responses, a different of 0.05 doesn’t seem like very much. But we have statistical methods to quantify this intuition. 

Behold the Central Limit Theorem. Long story short, as n→∞, our distribution of cellular responses will approach a normal distribution. Well, more specifically,
 
Let’s look back at responses to H1 and Control:

Control:	n = 10		x ̅= 0.1468		s=0.1310
H1:		n = 10		x ̅= 0.0759		s=0.0481
	
s is the sample standard deviation, which is the square root of the sample variance. The sample average is to the mean what the sample variance is to the variance (μ is the mean and σ^2 is the variance).

So according to the CLT, these two samples can be approximated by two different normal distributions: N(0.1468,0.1310) and N(0.0759,0.0481) respectively. These are what the graphs look like:

 

So how different are these distributions? Well the centers are 0.0709 away from each other, we then normalize this by the “standard error”, which is
√((σ_1^2)/n_1 +(σ_2^2)/n_2 )

This would all be fine, except (there are a lot of exceptions as we violate more and more assumptions!) we don’t know σ_1 and σ_2, which are the population errors. We are estimating this with s_1^2 and s_2^2, that is the sample variances. So I wasn’t really telling the truth when I said they could both be approximated by normal distributions. They can be approximated, however, by the Student’s t-distribution. Our statistic is the same:

(x ̅_1-x ̅_2)/√((s_1^2)/n_1 +(s_2^2)/n_2 )
Except for some minor pedantic letter changes. Calculating this for our cellular responses to Control and H, we get:

1.60610036928039

The big difference between Z-Test and T-Test is the table you look at, at this point. Since this is a t-distribution, we look at a t-table. The first thing you’ll notice is “Degrees of Freedom.” (That’s because as n gets larger, our sample variance gets closer to the actual population variance, and so the t-distribution gets closer to a normal distribution). Degrees of freedom is equal to 2*(n-1), so for us 18. We see 1.6 falls somewhere between 0.9 and 0.95. So p > 0.05.

All this to say: when you see a Z-Score in the data, it’s actually a T-Score, and the response is significantly different from the control response (assuming 10 repetitions) if the Z-Score is greater than 1.74 (per the t-table.)

A t-test is only one kind of statistical test. Given two distributions, you can devise a test to determine if the distributions are the same or not. A z-test is used when you have two normally distributed samples. A t-test is used when you have two Student’s t distributed samples. There are many more tests, and each one has its own assumptions and usefulness. 


Population Distributions 

Histograms are an attempt to uncover what the population distribution looks like. When we are collecting data from almost all the cells in the tectum, we can be fairly sure our sample distribution is very close to the population distribution. 
 
This is a histogram showing the Z-Score for H1 in fish Frodo. Our previous example, ROI 1242, is adding 1 to the bar representing the range 1.5 – 1.75. The next thing we do is normalize the histogram, so that we can compare easily two different fish.
 
It looks the same, except the Roi Count is different. This is for Measure Theoretic reasons as explained (or more correctly not explained) in our section on continuous distributions. If you’re curious, multiply the y axis numbers by the bin size (0.25) and then multiply this number by the total Roi Count, you would get the same numbers. 

 
This is simply a different way of looking at the same data. Instead of plotting the Roi Count for each Z-Score, we’re plotting the running sum. The first graph is called the PDF (probability density function) because it is graphing a “density” of probability at each spot along the x-axis. The second is called the CDF (cumulative distribution function) because it is the cumulative graph. If you remember calculus, the CDF is the integral of the PDF and the PDF is the derivative of the CDF. 

How to interpret these

One things you’ll notice about the PDF for H1 is that it is pretty symmetric around zero. Remember that a Z-Score of 0 means than there is no difference whatsoever between the ROIs responses to this stimulus and the control stimulus. 

If we look at the same distribution, but for stimulus H5 we see it is skewed to the right:

 


We can see this better if we plot them on top of each other as line graphs:
 
 As a CDF, it looks like this:
 
The fish seems to be more responsive to H5 than H1, because many more cells have a higher Z-Score to stimulus H5 when compared to H1. In fact, the entire distribution of H1 seems within ±2 Z-Scores. One may interpret this as noise, and that in fact the fish didn’t really respond at all to H1. If we plot the mean Z-Score for each horizontal stimulus (the mean being a measure of the center of the distribution, and being affected by skew) we get this:
 
My interpretation of this is that the fish could not see the top three horizontal bars. 
Pipeline Overview

 

This is the GUI interface for the function RunExperiment.m. 

Stimulus Types Overview

	Calibrate Setup: This simply displays the display area defined by the parameters Square Size (see parameter overview). This is useful for making sure your screen is aligned properly.

	Random Squares: This stimulus type presents squares in different spatial locations. Used for receptive field mapping. The field Num Squares defines the number of squares that are shown, i.e. if 6 is selected, the display field is divided into a 6 x 6 grid, and for each stimulus presentation, one of the grids is activated. The list for Num Squares is therefore the factors of the parameter Square Size (see parameter overview). (1,2,3,4,5,6,10,12,15,20 are all divisors of 300). The control stimulus is a blank screen.
 

	RF Bars: This stands for receptive field bars. It is similar to Random Squares, except instead of squares it displays bars that are horizontal and vertical in orientation. This maps the azimuthal and elevation separately. 

	Brightness Levels: This displays different levels of brightness, the number of levels being defined by the parameter Levels. In this example, 10 levels will be displayed, that is images with intensity levels {0.1, 0.2, …, 1}. The control stimulus is a blank screen, i.e. an intensity level of 0.


 


	Spatial Frequency: This displays sinusoidal gratings with different frequencies. These frequencies, similar to Num Squares are all of the factors of the width of the screen. For example with a width of 800 pixels, there will be 16 frequencies; sinusoids with periods of {800,400,200,160,100,80,50,40,32,25,20,16,10,8,5,4}. Note that periods of 1 and 2 are not shown due to aliasing (analysis indicates we shouldn’t be showing a period of 4 either, but for now this frequency is still included). The sinusoid then counterphases with a frequency of 5 HZ (hardcoded.) The control stimulus is a static presentation of the previous spatial frequency to maintain average light levels coming from the screen. For more information, see Spatial Frequency Stimulus Information.txt. 

	Direction: This shows moving sinusoidal gratings moving in the defined directions. The parameter Angles denotes the interval between angles. E.g. if angles = 5, that means grating will be shown moving at 5 degrees, 10 degree, 15… etc. We tend to use angles = 30. This gives us 12 direction. For the cardinal directions, choose angles = 90. The control stimulus is a blank screen

 

	Orientation: Shows a bar intersecting the center of the display area at defined angles, similar to Direction. Currently, the only way to change the width of the bar is by changing the code directly.

	Radii: This shows circles of different radii centered on the display area. Radii are linearly spaced from 0 to half the height of the screen, with the number of radii defined by the parameter Levels (similar to Brightness). The control stimulus is a blank screen (a radius of zero).

	Looming: Created by Michael Lynn, this presents a looming stimulus, with the speed of looing defined by radius/velocity and the starting size of the circle defined by Min obj size. The control is a blank screen.
Parameter Overview

	Height/Width:  This is the height and width of the screen on which the stimulus will be presented. In this example a 480x800px LED screen is being used. This is important for determining the size of the stimulus being presented, especially for stimuli like Spatial Frequency and Radii.

	Square Size:  This is the size of the part of the screen where you want to display your stimuli. This is important for stimuli such as Random Squares and RF Bars. Currently, the display area can only be a square, and is centered in the middle of the screen. You can adjust the height of the area with the field Buffer Size.

	Buffer Size: This is the number of pixels from the bottom of the screen to the bottom of your desired display area. For example, if your screen has a height of 480px, a display area of 300x300px and you want the display area to be perfectly centered on the screen, you would need to set the Buffer Size to 90.

	Stim Length: This is the length of time each stimulus will be displayed for in seconds. In the example, the stimulus will be presented for 200 ms.

	Rest Time: This is the length of time between stimuli, during which the “Blank” or “Control” stimulus will be presented. In the example, each stimulus will be presented for 200ms followed by a 5 second rest.

	Background: This is the brightness of the background. 1 = white, 0 = black. In between are different shades of grey.

	Contrast: This defines the contrast between the background (see Background) and the stimuli. If contrast is 1, and the background is 1, the background will be white and the stimuli will be black. Alternatively if the background is 0, the background will be black and the stimuli will be white. We find black stimuli on a white background elicit the strongest responses. If the background is less than 0.5, the stimulus will be Contrast brighter than the background. Otherwise the stimulus will be Contrast darker than the background. E.g. if the background is 0.5 and the contrast is 0.5, the stimuli will be white on a grey background. If the background is 0.49 and the contrast is 0.49, the stimuli will be black on a grey background.
	
Execution Overview

The parameter Repetitions defines the number of repetitions of each stimulus (I draw the distinction between different stimuli, e.g. circles of different radii, and different stimulus types, which are radii, random squares, spatial frequency, etc.) 

On the computer connected to the microscope, open ThorSync and ThorImage. Make sure that ThorImage has trigger input enabled and is connected to ThorSync. You will also have connect ThorSync to ThorImage. There are boxes for this in each program respectively. Also ensure raw data capture is enabled (otherwise the images will be saved as tifs, which contain a lot of redundant metadata in each image.) Under the cancel button on the stimulus generation GUI, there is the run time of the stimuli. Adjust the number of frames collected accordingly.

Once all the parameters are appropriately chosen and the stimuli are generated, a random permutation of the stimuli is generated. 

Next a five volt, one second trigger is sent to ThorSync through the ao1 port of the National Instruments device USB 6009, initiating image capture.

The permutation of the stimuli is then presented. By the end of the experiment each stimulus, including a control stimulus, will have been presented n times, where n is the number of repetitions. 

After all the stimuli are presented, two text files are created. StimulusData.txt and StimulusConfig.txt. The former contains the post-trigger time in seconds of each stimulus as well as an identifying stimulus number. The latter contains the parameters used in stimulus presentation.

Notes and Troubleshooting

Sometimes the NI device is not found, or the trigger can’t be sent. We’re still not sure why this happens sometime, but sometimes restarting MATLAB with the device already plugged in solves the problem. Otherwise, try restarting your computer.

If you click on the RunExperiment GUI while the stimuli are being presented, the stimuli may start being presented on the GUI. So don’t click on the GUI while the experiment is running.

If your selected folder doesn’t have write permission enabled, your stimulus data won’t save. The data will still be printed on the screen, so you can copy and paste it into a text file.

You can edit RunExperiment.fig with MATLAB’s GUIDE (GUI Development Environment,) which is helpful to change the default values for the stimulus parameters. You can also defined them in the code RunExperiment.m. Otherwise, update the stimulus parameters each time you launch RunExperiment.

You should save the stimulus files in a folder with the same name as the one in which you save the image data. This will allow the automatic merging of stimulus data and image data into a single folder later.
 
Data Analysis

You should have the following files in a single folder:

	Episode001.h5
	Experiment.xml
	Image_0001_0001.raw
	StimulusConfig.txt
	StimulusTimes.txt
	ThorRealTimeDataSettings.xml

Otherwise, the data analysis function will yell at you and refuse to do anything. The only exception is if you folder contains the word “darkness” in its name. In this case, the function will assume you were collecting data without any stimulus data, and so only requires Image_0001_0001.raw and Experiment.xml. 

Run extractData(Folder), where Folder is a string containing the path to the folder in which all your data for the experiment is stored. This will generate two files:
	“(Folder).mat”
	“Analysed (Folder).mat”
The first contains the raw pixel brightnesses for each identified ROI, the second contains the analysed data, i.e. computes ΔF\/F_0 and calculates responses to each stimulus as average ΔF\/F_0 as well as Z-Score as compared to the ROI’s response to the blank stimulus.

After running extractData, and you have all your experiments of the same stimulus type compiled in a folder, you can run the function sampleData.m. This will create a file Sample.mat in the folder which contains a sample for n cells from each fish, where n is the number of cells in the fish with the fewest number of cells. This ensures no one fish is weighted more than others in a pooled analysis. 

Notes and Troubleshooting

“(Folder).mat” contains the structures header and ImageData. Extracting the data from the large image file takes up the majority of the analysis time. If you wish to change some things in the analysis part of the function, you can also run extractData(header,ImageData) and only the analysis part of the function will run.

The way the hard drive is set up, there is a folder for each stimulus type as well as a folder for new data. I recommend putting all data into the new data folder and running this script:
 
pwd outputs your current folder. Navigate to the new data folder in MATLAB, run this script, and the function will run on every subfolder. Then you can move the folder, containing the analysed data, into the appropriate stimulus-type folder.
Analysed Data File Overview

Description of the variables contained in the data files generated by functions extractData and sampleData. 

Analysed (Folder) .mat

header.				
	FileName	The name you gave the experiment
	RoiCount	Number of ROI
	TimeLapse	Total experiment run time
	FPS
Frames	Capture speed
		Number of frames recorded
	Slices	Number of slices recorded
	ImageWidth	Image width (pixels)
	ImageHeight	Image height (pixels)
	fieldSize	Length of image field in microns
	zScale	Distance between Z Slices in microns
	zStart	Depth of first Z Slice
	FlyBackFrames	Number of fly-back frames
	RoiMask	1 x (Slices) cell array. Each cell contains a p x 2 cell array where p is the number of ROIs in that slice. The cells in the first column contains the x coordinates and the second column contains the y coordinates for each ROI 
				
AnalysedData.			
	Times 	Time of each frame for each ROI. N x T matrix
	dFF0	ΔF\/F_0 each ROI at each frame. N x T matrix
	RoiCoords	Coordinates of each ROI. 3 x N matrix
	Responses	RoiData(n).XCor data (see below) for each ROI, averaged over each repetition of the stimulus. N x (StimuliCount) matrix
	ZScore	ZScore for each ROI and each Stimulus. N x (StimuliCount – 1) matrix.
				
RoiData(n).	
	Brightness	Brightness profile of Roi n
	Coordinates 	Coordinates of Roi n
	XCor	Stimulus Count by Repetition Count matrix containing the average ΔF\/F_0 for the 2 seconds following each stimulus presentation.
		
StimulusData.			
	Raw 	3 x n matrix. First column is simply the count 1 through n. The second column is the time of that stimulus. The third column is a description of the stimulus, which is different for each stimulus type. 
			
			
			
			
	Times 	 A copy of the second column of the raw data
	Configuration.	
		StimuluiCount	Number of different stimuli presented
		Repetitions	Number of repetitions
		Type	Stimulus type. Use stimType.m to decode
		DisplayLength	Length of stimulus
		RestLength	Pause between stimuli
		PlusMinus	Amplitude of up-down from grey background
		Number	Number of stimuli per repetition
		Height	Height of display window
		Width	Width of display window
		BottomPad	Verticle offset of display area
		Area 	Size of display area
		Background 	Shade of background between 0 and 1


Sampled.mat
RoiMin	Number of ROIs in fish with fewest ROIS
Responses	RoiMin x StimuliCount x FishCount matrix of ΔF\/F_0 data
SI	RoiMin x FishCount matrix of selectivity index (1-min⁡〖ΔF\/F_0 〗/max⁡〖ΔF\/F_0 〗 )
XCor	RoiMin x StimuliCount x Repitition x FishCount matrix of ΔF\/F_0 data
Zscore	RoiMin x StimuliCount-1 x FishCount matrix of Z-Score Data



 
Working with the Data (with Practical Examples)

Making Graphs

At this point, your folders should hopefully look something like this:

	Data
	Stimulus Type 1
	LPS
	Fish 1
	Fish 2
	Etc.
	Control
	Fish 1
	Fish 2
	Etc.
	Stimulus Type 2
	LPS
...
		…

(This is how the hard drive containing our calcium data is set up)

Now one thing to remember is there is no right way to do anything. All that matters is that it works. sampleData also saves these variables as excel files. However, in this section, I’ll cover how to do things in MATLAB.

You can see in the current folder panel, we have 13 Control fish. As explained before, the first thing sampleData(pwd) will do is loop through every fish in the current folder and find out what the smallest ROI count is. Then it samples randomly that many ROIs from each fish and compiles them in one location.
 

After this is done running, these are the variables that we have in the Sampled.mat file:
 

(MATLAB doesn’t show the size of XCor, so here it is explicitly)

 


As you can see, the length of last dimension in each variable is the number of fish we have. (Think of the 3D variables as a cube of numbers. Each level is a plane of numbers associated with a single fish. Think of the 4D variable as…I guess 13 cubes. 4D is confusing)



You can see the length of the first dimension is the number of ROIs. So, for example, SI is a matrix of numbers containing the selectivity index for each ROI in each fish like so:

	Fish 1	Fish 2	…
ROI 1	0.546597353034439           	0.401421952472869	
ROI 2	0.47712133124981          	0.34727599450338	
…			

(Note: ROI 1 doesn’t correspond to ROI 1 in Fish 1, it is just the first randomly selected ROI in each fish.)

But we’re looking at brightness data, so the more interesting variables here are ZScore and Responses, both of which are three dimensional. Let’s ignore the third dimension, and just look at the first two (i.e. looking at a single slice of the data cube)

Each slice of Responses is a 1791 x 11 matrix of numbers. The second dimension represents the 10 brightness levels + 1 control stimulus. The ZScore compares the brightness responses to the control responses, so it doesn’t have a ZScore for the control response; hence, its second dimension represents only the 10 brightness levels.

Now that we understand the data a bit better, let’s do something with it.
 

Here we take the mean of the variable ZScore along the first dimension, that is, along the ROI dimension. In the theory section we did this for a single fish and got this:
 


We’ve just gone and done this for 13 fish simultaneously.

We then permuted the variable, that is, we swapped the dimensions around. Now dimension 1 is the stimulus dimension, dimension 2 is the fish dimension, and the collapsed dimension of ROIs is pushed to the back so it can be ignored.

 

Now we’ve calculated the mean and standard deviation along the second dimension (the fish dimension.) The syntax for std and mean are slightly different. As you can see, there is a [] that needs to be inserted for the std function.

Now to get standard error:

 

Here we take the size of ZScore’s third dimension (the fish dimension) which is 13, take the square root (sqrt) and divide the variation by this. We can now plot out the data as errorbars:

 
 
 

This formats the graph nicely. I set the x-axis ticks to the 1,2,3,…,10 and then labeled them 0.1, 0.2, …, 1.0. All the other lines are fairly self-explanatory. “gca” refers to the current axes.

Now our graph looks like this:

 

If you want to center the data in the graph, you can change the x limits:
 
 


We can then repeat this entire procedure with the LPS Folder, but first I like to do this:

 

This saves all the current variables into a structure called Control. This way the variables won’t be overwritten by the LPS variables, and we can work with both of them at the same time.

Now we can do the same for the LPS Folder.

 
 
Now we can plot both on the same graph. If you want to save the figure as a picture make sure to change the font size on the graph like in the last line here. Hold on ensures the second plot doesn’t overwrite the first plot, allowing both to appear at once.

 

 
Finally, a legend:
 

 
The exact same code can be used for the spatial frequency data, except the x-axis a bit trickier.

Spatial Frequency Stimulus Information 

Full Screen Width:        11.5 cm
Screen Pixel Width:       800 px
Visible Width:                6.5 cm
Visible Height:               4.0 cm
Distance From Screen:   2.3 cm

	Cycles Width
(Pixels)	Aprx. Spatial Frequency*
(Cycles/Degree)
Stimulus 1	800	0.0073
Stimulus 2	400	0.0147
Stimulus 3	200	0.0293
Stimulus 4	160	0.0367
Stimulus 5	100	0.0587
Stimulus 6	80	0.0733
Stimulus 7	50	0.1173
Stimulus 8	40	0.1466
Stimulus 9	32	0.1833
Stimulus 10	25	0.2346
Stimulus 11	20	0.2933
Stimulus 12	16	0.3666
Stimulus 13	10	0.5865
Stimulus 14	8	0.7332
Stimulus 15	5	1.173
Stimulus 16	4	1.4663



*Does not include distortion due to flat screen. Naively calculated as:
    T = compFact(800)/(180/pi*2*atan(11.5/(2*2.3)));
    T = T(1:16);

compFact(n)
  Input:  Integer
  Output: All factors of n

 


 

“figure” creates a new figure. We also called errorbar a bit different this time. We defined the x coordinates with the first parameter “log(T)”. Previously we didn’t define the x coordinates, and got around it by labeling the x-axis differently. Either way works. Because the spacing is linear for spatial frequency, defining the x coordinates explicitly is a lot easier.

Making Videos

The function BuildVideo(Folder,FrameRate) will create a video with averaged frames for each stimulus. For example
 
Will create a video for experiment Cassian spatial frequency, with 10 frame per second. Since each stimulus response lasts 25 frames, this entire video will last 25*17/10 seconds

Exporting Data to Excel

What data do you want, and how do you export it to Prism? runLinearModel(pwd) will run a linear regression for each cell. This will take a while…
For brightness, it solves the linear regression for the brightness levels 3 to 9. For spatial frequency, it solves the linear regression for spatial frequency stimuli 1 to 9. As you can see from the graph on the previous page, this is where the trend tends to level out.

The x - intercept, slope, and R-squared value are then saved under “LM” in the Sampled.mat file

 

Suppose you want to save them all in an excel file, with different sheets for every fish.

 

The first parameter is the file name. The last parameter is the sheet name. The second parameter is the data you want to save (must be 2D).

This saves three columns of data. The first, second, and third column are the XIntercept, Slope, RSquared respectively. 

If you wanted to put all the same properties on the same page, with different pages for each property, it is very similar.

 

Remember the first dimension is the vertical dimension, and the second is the horizontal.
This creates a ~2MB file with 15 sheets. 12 for each fish and its respective ROI’s parameters, and another 3 with each parameter populated with the ROIs of each fish.

Using xlswrite should give you the power to handle the data in whatever way you wish, be it MATLAB, Excel, or PRISM. Just a few last reminders:

	You can only write a 2D variable
	You must move any dimension of size 1 to the last dimension using permute
Example: ZScore. ZScore is 3D, which means you have to specify at least one dimension before saving. For example: ZScore(:,:,1) will take all elements along the first two dimensions, while specifying the third (the fish dimension.) 
 
 As you can see, the output is two dimensional. On the other hand, ZScore(:,1,:) WON’T work as you can see:
 
Even though technically there are two dimensions, it’s still a 3D variable in MATLAB, so we must permute it first:
 
As you can see, the second and third dimension were flipped, and any trailing size 1 dimensions are ignored, so the variable is now 2D.
	In a for loop, you can use the index in your sheet and file names, but you have to use this syntax:
 
