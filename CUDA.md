4 CUDA courses you can learn from for free:  
  
Every PyTorch call on a GPU ends up running CUDA kernels.  
  
These four show you how those kernels work, and how to write your own.  
  
1) NVIDIA: Modern CUDA C++  
  
This is NVIDIA's own tutorial on GitHub.  
  
It has notebooks with exercises, the lecture slides and a 3-part video class on the NVIDIA Developer YouTube channel.  
  
You start with parallel algorithms, move to asynchrony with CUDA streams, then write your own kernels.  
  
The notebooks run in Google Colab, so you can start without a GPU of your own.  
  
Tutorial: [**https://lnkd.in/gPHxWuEq**](https://www.linkedin.com/safety/go/?url=https%3A%2F%2Flnkd%2Ein%2FgPHxWuEq&urlhash=0hIF&mt=lsrrk2KRP2sntsMVoqdtnn7zm9Y00OD-DeAwz4ShNIeeQSKGT0hPbwciyGvvXuHah1c3jAEVXnSJx2JnP8iVgxN_2sMPLCZWYyTROHnJAws3POAJppMCSt6iEVytMlpz5_W9HseUcx6Z2pkCpqIcSBhk5wk6hePT5L4JuzrXRl0boN5OvWm2UJn8g3nEyhDqwfk&isSdui=true)  
Videos: [**https://lnkd.in/gmcUQun7**](https://www.linkedin.com/safety/go/?url=https%3A%2F%2Flnkd%2Ein%2FgmcUQun7&urlhash=AyTU&mt=Scjv7Ud5ZKc-6MEpRIIVrx7JDt5ewSAS2ux1T8HeAEjh5VZj18x9236DakzfQVSMMeLhVqA2aevs9zJ-gK9ZLMr3ZjUmE59okjkpNoMejcpFw4d_LBiSF9i2YwLmJDb4y3z4_rud2kk9NEsGsmRAovzq79WDZqQ4C65tiZibmsAre5_Diz6dOdVl6PvXHmTxwXA&isSdui=true)  
  
2) freeCodeCamp: CUDA Programming Course  
  
Elliot Arledge teaches it in one video of about 12 hours.  
  
It opens with setup and a C/C++ review.  
  
Then you write your first kernels, use the CUDA API, speed up matrix multiplication and build custom PyTorch extensions.  
  
The last project is an MNIST multi-layer perceptron.  
  
[**https://lnkd.in/gXBgwdXe**](https://www.linkedin.com/safety/go/?url=https%3A%2F%2Flnkd%2Ein%2FgXBgwdXe&urlhash=_Ij4&mt=mgFIZtoiK4CwQIwn_74Nj7duyL5ls2jYW_emaLCz22Seqo1N-EHMi7OLVOfbXHoQ1g3ENf1THFQ_ZSDEMKOVl1ABrNe08Ny8bzUQgPOhLIWPSHyjWbFV2LJaY1tI1n9Co9Cn1_MJ4O8ezF95-Y4N0K8tTeBOPa27P9-kbr2Mz6anxK5wqpZ3E7AjnWpFJg7Hg0I&isSdui=true)  
  
3) University of Illinois: Applied Parallel Programming (ECE408)  
  
Steve Lumetta's Summer 2025 course page has every slide deck as a free PDF, plus links to the lecture recordings.  
  
You learn the CUDA parallelism model and memory model first.  
  
Then come tiled matrix multiplication, convolution, reduction trees, scan and histograms.  
  
[**https://lnkd.in/gXukj6VY**](https://www.linkedin.com/safety/go/?url=https%3A%2F%2Flnkd%2Ein%2FgXukj6VY&urlhash=4odU&mt=SEQugEjeg8AarTI-wilsgZJJOV4P9whutkaZwbip_unLQBofPpeQ1f1iJwWt_W8uJ59WHJx6Th5k7HEIUTKoRCVbDFdwp8qrdV7TI6qXXBp8A1jtOUoce42GoeIx7pzmEExA7agymnj_lgC4ysLm5F-ADeCop4gGXL2xxvMM3_5NGTn2g4IHefNBoptd1wkFfBE&isSdui=true)  
  
4) University of Oxford: CUDA Programming on NVIDIA GPUs  
  
Mike Giles and Wes Armour teach it as a one-week course in Oxford each summer.  
  
The in-person week has a fee unless you are at Oxford. The lecture slides and all 12 practicals are free to download.  
  
The lectures cover memory types, synchronization, warp shuffles, libraries and tools, and multiple GPUs.  
  
[**https://lnkd.in/g_HzxMYJ**](https://www.linkedin.com/safety/go/?url=https%3A%2F%2Flnkd%2Ein%2Fg_HzxMYJ&urlhash=TJTD&mt=qlhXsOIaxAymVEJbIalYIzr9wOAmiWUWVmhBXfTvtR1MFuK-SZJR583h_vFTgWUKziQYt0oneOahhucAPNcBQZdftYeFcbOjq6Z4RRo1pXNcjyhFCOVQ5tocq9pf4HW1q-20lZNDbuDZmpdRDmc5xitoqSRdOFvRqOYjHVQkIgUzDXJm2Wsp83i36L8-MPE0pMw&isSdui=true)  
  
Pick freeCodeCamp if you want working code by the end of the weekend.  
  
Pick Illinois if you want to know why the fast version is fast.