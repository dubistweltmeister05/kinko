[[Data Structures and Algorithms]]

## Problem statement
~~~
Given two strings ****txt**** and ****pat, t****he task is to return all indices of occurrences of pat within txt.
~~~

## Building the algo

The naive way of going about this, is to simply go index-by-index,and check if `pat` is to be found in `txt[i`. Use `strncmp(txt[i], pat, strlen(pat))`, and if it returns zero, we have an occurrence at index `i`.



Disable Wi-Fi MAC address randomisation for your Airtel connection:
```
nmcli connection modify "Airtel_DK" 802-11-wireless.cloned-mac-address permanent
```

