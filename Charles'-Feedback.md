Peer review of [Xiaotao's Coursera assignment][ghpages]
test
### Group discussion topics

* Using `%>%` (compactness vs code clarity)
* head()ed tables (details vs document clutter)
* Get `knitr::kable` to stop messing up tables
* Fix ggplot alpha legend names

### 0.1 Loading and preprocessing the data

* `knitr::kable` really isn't working here, not sure why. It's not
  honoring column boundaries and smushing everything together.
* I'd like your feedback on these two approaches (I'm curious if
  there's a clear benefit of mutate over direct assignment):

```R
df=mutate(df,date=as.Date(date, format = '%Y-%m-%d'))
## vs:
df$date <- as.Date(df$date, format = '%Y-%m-%d')
```

### 0.2 What is total number of steps taken per day?

* Pretty sure they wanted the x-axis to be days, not intervals, and
  report the absolute number of steps taken on each specific day.
* I have a box of newlines in my office, feel free to borrow some `:-P`
  * *Seriously, long one-liners are difficult to read*
* I need to become more conversant in I/O chaining. We probably also
  want to have a discussion as a group to decide where to use it. I
  have some concerns that it obscures information flow and may make it
  harder to debug.
* In general I need to familiarize myself with [d]plyr methods.
* I like the use of your summary tables. We should discuss when they
  are informative versus cluttery.
* You and I get different values for mean and median. This is because
  you have 61 days in `df.day_sum`, and have represented NA values as
  zero, while I end up with 53, the difference being 8 days with no
  data. I don't think you should count those days in your
  calculations:

```R
df.day_sum$date[ df.day_sum$total_step == 0 ]
[1] "2012-10-01" "2012-10-08" "2012-11-01" "2012-11-04" "2012-11-09"
[6] "2012-11-10" "2012-11-14" "2012-11-30"
mean(df.day_sum$total_step)
[1] 9354.23
sum(df.day_sum$total_step) / 53
[1] 10766.19
```

* Ick. `kable` is mangling the tables again.

### 0.3 What is the average daily activity pattern?

* I don't like the points added to the line graph, I think they
  obscure small fluctations in some cases.
* The `$interval` field is messed-up, and needs correction. It's
  discontinuous, having hours every 100 minutes.

### 0.4 Imputing missing values

* Do you need the last `[1]` here?

```R
value=filter(df.time_sum,interval==i)$median_step[1]
```

* Ack! [Needs newlines!][xkcd] Ok, it's not *that* bad, but Wrapping
  is Good&trade;.
* I really liket that plot!
* You have the [same issue I did][UglyAlphaLegend], which is ggplot
  adds a non-helpfully-named legned for alpha-colorized data ("0.5" in
  your plot, "0.1" in mine). I want to learn how to either suppress
  that, or at least change the labels.


### 0.5 Are there differences in activity patterns between weekdays and weekends?

A general comment - I think you should explicitly state, in
human-generated text, the conclusion for "question" sections. Here you
show a tiled pair of graphs, but you don't make a specific conclusion,
you leave it up to the reader. You should make a statement of some
kind, even if it's just "Yes." (though hopefully a bit more nuanced
than that).

### 0.6 for double check the result

I think I know what's going on here. The NA values are not randomly
distributed, there are 8 full days that have no data (presumably s/he
was not wearing the accelerometer those days). So your imputed sums
will be equal when distilled down to days.

[ghpages]: https://nhyda.github.io/RepData_PeerAssessment1/PA1_template.html
[xkcd]: https://xkcd.com/1513/
[UglyAlphaLegend]: https://github.com/maptracker/RepData_PeerAssessment1/blob/master/figure/unnamed-chunk-8-1.png
