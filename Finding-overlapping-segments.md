In this section I shall describe the procedure for finding overlapping segments of data, starting of with the simple case of two stations and then moving on to the more complex case of n stations. 

## Motivation

When dealing with any datasets taken for multiple sites the data had to be, at one point or another, concatenated and combined from several individual time series into one multi-site dataset. Data from BiSON is no different and, given time series from 6 individual stations, we want to combine them all into one overall time series. This will lead to a increase in signal to noise due to the reduction in the white noise levels where the data overlaps. Therefore finding and combining the overlapping segments from different stations is important in providing the best combined time series we can.

## Two stations

We shall first look at the case of two stations and combining their individual time series. This is a simple and relatively easy procedure due to the fact that there are few combinations to keep track of and less data that needs to be stored.

The overlapping segments between the two stations can be found with one very simple condition, we want the indices of the data where both stations are taking data at the same time. So if we had two datasets, a and b, then (in python) we do
``` python
idx = np.where((a != 0) & (b != 0))
```
From this we can also get the indices where there is no overlap between the stations by taking the indices not in ``` idx ``` which is done using the ``` numpy ``` function ``` np.setxor1d ```. Having both sets of indices substantially simplifies the procedure and means we do not have to deal with station timings or calculating sunrise and sunset times as in previous versions of Blue.

Simply having the indices of overlapping regions is not enough as we do not know the duration of these regions or where they start and finish, so for the purposes of stitching the data this is not acceptable. Therefore we use the ``` groupby ``` function to solve this problem

``` python
for k, g in groupby(enumerature(overlap), lambda (i,y): i-y):
    x = map(itemgetter(1), g)
```

The small chunk of code above does all of the heavy lifting in terms of taking in the overlapping indices and looping over each contiguous set of overlaps. As a result we end up with the variable ``` x ``` which contains the indices of a contiguous chunk of data in an overlapping region, from which we can then go on to calculate the noise properties of and combine.

When calculating the noise properties we want to minimise the low frequency noise and so if the length of the overlapping segment is greater than or equal to 125 the FFT of that section is taken and the figure of merit is calculated as one over the total power contained in the region between two chosen frequencies. If the segment is shorter than required the variance of the data is taken as the figure of merit instead. Since both of these values approximate the variance in the overlapping region we can combine the data in the following way, given two stations ``` a``` and ```b``` for which the indices of the first overlapping region are given by ``` x```

``` python
total_var = var_a + var_b # total variance
combination = var_a / total_var * a[x] + var_b / total_var * b[x]
```

The variances for each station ```var_a``` and ```var_b``` would be calculated as given above and for each station the variance is normalised by the sum of the variances for the stations being combined such that the amount of each station being used in the combination is in the range 0 to 1.

Once the overlapping regions have been combined the addition of the non-overlapping regions is trivial. This simply involves including the data from each station which is not not overlapping and not equal to zero (i.e. is taking data).

But we cannot just leave the data in this state if we want to make all of the improvements we can and so the final step is to stitch the data. But this will be discussed in the next page of this wiki.

## n stations

Blue treats overlapping regions as separate events and does not treat the discontinuity introduced!