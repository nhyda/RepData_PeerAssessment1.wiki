## Xiaotao's Comments  
### Discussion point
* days of missing data should count as 0 or NULL  

>I copy the assignment instruction here below for comparison.  
>doesn't format perfectly for the wiki  
>I think we should follow course review instruction for our review purpose  

### Loading and preprocessing the data  
Show any code that is needed to  
1. Load the data (i.e. `read.csv()`)  
2. Process/transform the data (if necessary) into a format suitable for your analysis  
>it is very cool to translate intervals into real time  

### What is mean total number of steps taken per day?  
For this part of the assignment, you can ignore the missing values in the dataset.  
1. Make a histogram of the total number of steps taken each day  
> it is not the histogram the instruction is looking for,   
> but the graph is rather informative for those days that missing data  

2.Calculate and report the **mean** and **median** total number of steps taken per day  
> i would use a non-scientific value here  

### What is the average daily activity pattern?  
1. Make a time series plot (i.e. `type = "l"`) of the 5-minute interval (x-axis) and the average number of steps taken, averaged across all days (y-axis)    
2. Which 5-minute interval, on average across all the days in the dataset, contains the maximum number of steps?

> the real time annotation and color looks great  
> In you label, you are using the wrong interval number, interval 835 shouldn't be 8:35am  
> it is also very interested to see a steps hike between 15:30 and 16:00, afternoon tea?  

### Imputing missing values

Note that there are a number of days/intervals where there are missing
values (coded as `NA`). The presence of missing days may introduce
bias into some calculations or summaries of the data.

1. Calculate and report the total number of missing values in the dataset (i.e. the total number of rows with `NA`s)

2. Devise a strategy for filling in all of the missing values in the dataset. The strategy does not need to be sophisticated. For example, you could use the mean/median for that day, or the mean for that 5-minute interval, etc.

>it is definitely better approach to separate weekend and weekday  
>I would make a data frame/matrix instead of hash  
>with interval as row, weekend and weekday as column, much easier to debug and code

3.Create a new dataset that is equal to the original dataset but with the missing data filled in.  
4.Make a histogram of the total number of steps taken each day and Calculate and report the **mean** and **median** total number of steps taken per day. Do these values differ from the estimates from the first part of the assignment? What is the impact of imputing missing data on the estimates of the total daily number of steps?

>again, bar plot for each day here instead of histogram  
>have a hard time to understand the graph "specific changes due to imputation"  
>it almost impossible to understand it without looking at the code  
>i think the smear of dots is very confusing

### Are there differences in activity patterns between weekdays and weekends?

For this part the `weekdays()` function may be of some help here. Use
the dataset with the filled-in missing values for this part.

1. Create a new factor variable in the dataset with two levels -- "weekday" and "weekend" indicating whether a given date is a weekday or weekend day.

1. Make a panel plot containing a time series plot (i.e. `type = "l"`) of the 5-minute interval (x-axis) and the average number of steps taken, averaged across all weekday days or weekend days (y-axis). The plot should look something like the following, which was created using **simulated data**:

>the instruction require a two panel plot  
>it is a little hard to distinguish weekend and weekdays when they are overlapping in color  
>i think you have already converted interval to time of day and use them as label before. 
>should be easier reuse those by joining the data frame. 

>I figure out how remove the unwanted legend, by adding the following after geom_point
>scale_size_continuous(guide=F)+  
>scale_alpha_continuous(guide=F)+

**Your plot will look different from the one above** because you will
be using the activity monitor data. Note that the above plot was made
using the lattice system but you can make the same version of the plot
using any plotting system you choose.