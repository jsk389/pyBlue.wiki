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

The small chunk of code above does all of the heavy lifting in terms of taking in the overlapping indices and looping over each contiguous set of overlaps. As a result we end up with the variable ``` x ``` which contains the indices of a contiguous chunk of data in an overlapping region.


## n stations

Blue treats overlapping regions as separate events and does not treat the discontinuity introduced!