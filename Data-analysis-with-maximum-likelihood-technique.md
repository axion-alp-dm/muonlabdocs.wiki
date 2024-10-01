This page describes how you can analyze the data recorded with the MuonLab setup using the technique of maximum likelihood. 

The page is meant for students at the graduate (masters) level taking a lab course, such as the FY829 course at SDU. It's meant as a starting point for your data analysis and does not provide a step-by-step guide and what you're supposed to do (or not to do). There are some questions for you (marked with a box and with check mark ) to guide you through the analysis steps. Please discuss questions, your results, and how to present them with your teacher. 

# Literature

The analysis methods described here are very nicely described in Glen Cowan's book _Statisitcal Data Analysis_, published by _Oxford Science Publications_. (Unfortunately, this book is not available - at least I didn't find it - in the SDU library.)

The following chapters are relevant:
* Ch. 1 provides a very nice review of the fundamental concepts of probability. 
* Ch. 2.4 and 2.5 introduce the exponential and Gaussian distributions, which we will need in the following. 
* Ch. 4.1 and 4.4 review how you test hypotheses
* Ch. 5 introduces how you generally estimate parameters from a measurement. 
* Ch. 6 is __most relevant__ for us. Ch. 6.1, 6.2, 6.4, and 6.7 review how you find the best-fit value(s) or maximum likelihood estimator(s) for the model parameters for a given data set and how you estimate their uncertainty. 

You also might want to check out Glen's talks on Statistics 101 at the [phystat gamma workshop](https://indico.cern.ch/event/1122011/timetable/).

It also does not hurt to review the law of radioactive decays, described, e.g., in Wolfgang Demtröder, Nuclear and Particle Physics, Ch. 3.2.1. [SDU library link](https://link-springer-com.proxy1-bib.sdu.dk/book/10.1007/978-3-030-58313-2)

# The data analysis 

Here, we sketch how you will perform the data analysis. We will use `python` for the most part for the numerical calculations and plotting. We will use the python packages `numpy`, `scipy`, `matplotlib` and `pandas`. Optionally, for treating units and physical constants, we will make use of `astropy`. If you don't have these packages installed and want to analyze the data on your personal computer or laptop, we strongly suggest that you install them with a package manager such as `conda` or `mamba`. Alternatively, you can carry out the analysis on [SDU UCloud](cloud.sdu.dk) where the relevant packages are already installed. 


## Reloading the data 

If you followed the [instructions for setting up the MuonLab experiment](https://github.com/axion-alp-dm/muonlabdocs/wiki/Project-manual-for-FY829), you should, after a few days of data taking have collected sufficient data for analysis. The data is stored in `csv` format, i.e., a file with comma separated values. 

The easiest way to reload the data for further analysis is to use pandas. Assuming that your results are stored in a file called `results.csv`, you can reload them in this way:

```python
import pandas as pd

data = pd.read_csv("results.csv")
```

In a `jupyter notebook` you can now nicely display the data by just typing 

```python
data
```

For example, you can access the column with the muon lifetimes by typing `data['Lifetimes (ns)']`. You can plot a histogram of the data with `matplotlib`:

```python
import matplotlib.pyplot as plt

n, bins, patches = plt.hist(data['Lifetimes (ns)'])
```

- [x] Reload your data and generate a histogram for the lifetimes and the delta time columns. Try to choose a binning that nicely displays your results. Check the documentation of [plt.hist](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.hist.html), does it make sense to, e.g., plot the $y$ axis in a logarithmic scale? Give your plot correct labels for the $x$ and $y$ axes. 
- [x] What are the minimum and maximum observed lifetimes and delta time values? Check the [MuonLab documentation](https://www.nikhef.nl/muonlab/part6/Message_Protocol_MuonLab_III_v4.pdf) to find out about the time resolution of the measurements and the maximum possible values that can be recorded. Do your measured values agree with the values listed in the documentation?
- [x] For the delta time measurement, it might be necessary to perform some data cleaning, i.e., to remove data points with too high or too low values. Do you think that you need this in your case? What could be the reason for such extreme outliers? Implement code in `python` that can remove the outliers. 

## Maximum likelihood analysis

You are probably familiar with finding best-fit parameters using the method of minimizing the $\chi^2$, where the $\chi^2$ is defined as 

$$ \chi^2 = \sum_{i=1}^n\frac{(y_i - f(x_i, \theta))^2}{\sigma_i^2}, $$

Where $y_i$ and $x_i$ are your (one-dimensional) measurement points with associated errors $\sigma_i$. You want to describe your data with a model function $f(x, \theta)$ which depends the input $x$ and model parameters $\theta = (\theta_1, \ldots, \theta_m)$. Given $x_i$ and $y_i$ you can now minimize your $\chi^2$ function w.r.t. to your model parameters to find the best estimate for them. 

We could very well use the $\chi^2$ method in our case by applying the model of radioactive decay to our binned histogram data. 

- [x] Write down the law for radioactive decay. What are the model parameters? What are the measurement values $x_i$ and $y_i$ in our case?
- [x] What are the assumptions so that we can apply the law of radioactive decay?
- [x] Transform this law into a linear relationship. 

As it turns out, minimizing the $\chi^2$ is the same as maximizing the so-called likelihood function for data that follows a Gaussian distribution, i.e., your data is a random realization of a Gaussian random process. However, our data values of the measured times it takes the muon to decay, $t_i$, $i = 1, \ldots, n$ are not following a Gaussian distribution but an _exponential distribution_. (In the limit of many measurements, it is still fine to use the $\chi^2$ to determine the best-fit values of the parameters, but we will use the method of maximum likelihoods here). Its probability distribution function (pdf) is given by 

$$ \mathrm{pdf}(t, \tau) = \begin{cases} \frac{1}{\tau} e^{-t / \tau}, & t \geq 0 \\
 0 & t < 0
\end{cases}.$$

For a random variable $t$, the mean of the distribution is 

$$ \mathrm{E}[t] =\int_0^\infty t \mathrm{pdf}(t, \tau) dt = \int_0^\infty \frac{t}{\tau} e^{-t/\tau} dt = \tau $$

and the variance is given by 

$$ \mathrm{Var}[t] = \mathrm{E}[(t - \mathrm{E}[t])^2] = \mathrm{E}[t^2] - \mathrm{E}[t]^2 = \tau^2. $$

- [x] Derive the expressions for $\mathrm{E}[t]$ and $\mathrm{Var}[t]$ by solving the integral explicitly. 

The likelihood $\mathcal{L}$ gives the probability of measuring the data $D = (t_1, \ldots, t_n)$ given the decay time (our model parameter) $$\tau$ and follows an exponential distribution, 

$$ \mathcal{L}(\tau | D) = \prod_{i=1}^n \frac{1}{\tau} \exp\left(-t_i / \tau\right) = \frac{1}{\tau^n} \prod_{i=1}^n \exp\left(-t_i/\tau\right)$$

The _maximum likelihood estimator_ (MLE) of the decay time, $\hat{\tau}$, is found by maximizing the likelihood w.r.t. to $\tau$. We can equally find the maximum of $\ln\mathcal{L}$ to find $\hat{\tau}$. The log of the likelihood is 

$$ \ln\mathcal{L}(\tau | D) = n \ln{\frac{1}{\tau}} -  \frac{1}{\tau} \sum_{i=1}^n t_i, $$

from which we find

$$\frac{d\ln\mathcal{L}}{d\tau} = \frac{d}{d\tau} \left(n \ln{\frac{1}{\tau}} -  \frac{1}{\tau} \sum_{i=1}^n t_i \right) = -\frac{n}{\tau} + \frac{1}{\tau^2} \sum_{i=1}^n t_i \overset{!}{=} 0. $$

This is solved for the MLE

$$ \hat{\tau} = \frac{1}{n}\sum_{i=1}^n t_i = \bar{t}, $$

where $\bar{t}$ is the mean value of all measurement values $t_i$. 

- [x] Make sure that you understand these calculations and retrace the steps above. 

The bias of an MLE is defined through 

$$ b = \mathrm{E}[\hat{\tau}] - \tau = \frac{1}{n}\sum_{i=1}^n \mathrm{E}[t_i] - \tau = 0, $$

since $\mathrm{E}[t_i] = \tau, \forall i $. 

- [x] In your own words, what does the _bias_ stand for? What is the value of an unbiased estimator, i.e., $b = 0$?

For the variance, we find 

$$ \mathrm{Var}[\hat{\tau}] = \sum_{i = 0}^n \mathrm{Var}[t_i] = \frac{\tau^2}{n}. $$

Thus, the standard deviation on $\hat{\tau}$ is 

$$ \sigma_{\hat{\tau}} = \frac{\tau}{\sqrt{n}}. $$

Note that this is a function of the true (unknown) value of the decay time $\tau$. So what do we do to provide an estimate on the error on our MLE $\hat{\tau}$? The answer is simple: we simply replace $\tau$ in the above expression with $\hat{\tau}$, so that $\widehat{\sigma}_{\hat{\tau}} = \hat{\tau} / \sqrt{n}$. The reason we can do so lies in the transformation invariance of MLEs, i.e, if $\partial\mathcal{L}/\partial\theta = 0$ then this will also be the case for a parameter $a(\theta)$, which is a function of $\theta$, since $\partial\mathcal{L}/\partial a = \partial\mathcal{L}/\partial\theta (\partial a / \partial \theta)^{-1} = 0$. See Chapters 6.2 and 6.4 in Cowan's book for further details.

- [x] From your measurements, calculate $\hat{\tau}$ and $\widehat{\sigma}_{\hat{\tau}}$. 

The value of $\widehat{\sigma}_{\hat{\tau}}$ provides an estimate for the 1$\sigma$ confidence interval of the true parameter $\tau$. What does that mean? It means that true value of $\tau$ should be within the interval $\hat{\tau} \pm \widehat{\sigma}_{\hat{\tau}}$ with a probability $p = 1 - \alpha$ that corresponds to a Gaussian PDF with mean $\mu=0$ and $\sigma=1$ integrated between $\delta = \pm 1\sigma$. The integral over a Gaussian PDF can be written as 

$$ 1 - \alpha = \frac{1}{\sqrt{2\pi\sigma^2}} \int_{\mu-\delta}^{\mu+\delta} e^{-\frac{(x-\mu)^2}{2\sigma^2}} dx =
\mathrm{erf}\left( \frac{\delta-\mu}{\sqrt{2}\sigma}\right).$$

In the last equality, we have used a substitution and the fact that a Gaussian is symmetric around its mean to rewrite the integral in terms of the error function defined through

$$\mathrm{erf}(z) = \frac{2}{\sqrt{\pi}} \int_0^z e^{-x^2} dx. $$ 

We can use a little python snippet to evaluate $1 - \alpha$:

```python
from scipy.special import erf  # import the error function
import numpy as np

mu = 0
sigma = 1
delta = 1. * sigma
p = erf((delta - mu) / np.sqrt(2.) / sigma)
alpha = 1. - p
print(p, alpha)
```
- [x] Using this python snippet, what does $1-\alpha$ correspond to for $\delta = 1\sigma$?

The same confidence interval can be derived by considering a likelihood ratio test. A likelihood ratio test provides a quantitative way of evaluating which of two hypothesis, $\mathcal{H}_0$ (the null hypothesis) and $\mathcal{H}_1$ the alternative hypothesis is preferred by the data. For the null hypothesis, we take the likelihood evaluated at the MLE, $\hat{\tau}$. For the altenative hypothesis, we consider a different value of $\tau' \neq \hat{\tau}$ (we use a prime to distinguish it from the true value $\tau$). Since $\hat{\tau}$ maximizes $\mathcal{L}$, we usually have $\mathcal{L}(\tau' | D) < \mathcal{L}(\hat{\tau} | D)$. The likelihood ratio test is the ratio between these two likelihoods. In practice, we often consider the ratio of the log of the likelihoods multiplied with $-2$, 

$$ \lambda(\tau') = -2\ln\left(\frac{\mathcal{L}(\tau' | D)}{\mathcal{L}(\hat{\tau} | D)}\right) = -2 \left(\mathcal{L}(\tau' | D) - \mathcal{L}(\hat{\tau} | D)\right).$$

- [x] Convince yourself that $\lambda(\tau') \geq 0$ for all values of $\tau'$. 

For our case, $\mathcal{H}_1$ has one free parameter, $\tau'$, whereas for $\mathcal{H}_0$ all parameters are fixed. The difference of the _degrees of freedom_ (d.o.f.), $M$, is thus $M=1$. We can use a statistical theorem, called _Wilks' theorem_, to calculated the the log likelihood difference $\lambda$ that corresponds to a certain confidence level with probability $1-\alpha$. These values are tabulated for example in Table 40.2 in the [Particle Data Group review on Statistics](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-statistics.pdf). 

- [x] For $M=1$ use this Table 40.2 to look up the value of $\lambda$ that we need to achieve the same confidence level $1-\alpha$ that we calculated with our python snippet above.  
- [x] Plot the log likelihood ratio curve $\lambda$ around the MLE value $\hat{\tau}$. What is the value of $\lambda$ at $\hat{\tau} \pm \widehat{\sigma}_{\hat{\tau}}$? Does it meet your expectations? What is the shape of the likelihood curve?

# Your lab report / poster 

Your final report should report on your measurements and the relevant results. If you followed this page and answered the questions above you essentially have all the material you need. Specifically, for the muon life time, the analysis section of your lab report / poster should include:

* A high-quality plot of the measured lifetimes, e.g., as a histogram.
* The plot could also include a line for your best-fit model, i.e., a curve for the MLE $\hat{\tau}$. 
* Your results for the muon lifetime, $\hat{\tau} \pm $\widehat{\sigma}_{\hat{\tau}}$.
* A discussion whether your value of $\tau$ agrees with literature values. If not, what could be the reason?
* Optionally: a high-quality plot of the log likelihood ratio. 

# Analysis beyond the muon lifetime

If you have also measured with the difference in arrival times, you should also include the results in your lab report / poster. The arrival times should be distributed according to a Gaussian distribution, due to different interaction points in the detector, different light travel times of the scintillation light, a distribution of muon energies, contamination with background events, etc. You can also do this with a maximum likelihood analysis. This time, you have to find the MLEs two parameters: for the mean, $\hat{\mu}$ and the variance $\hat{sigma}$. For details, see Cowan's book Chapter 6.3. Your lab report / poster should include the following points: 

* A high-quality plot of the measured time differences, e.g., as a histogram.
* A line for your best-fit model for the Gaussian distribution with MLEs $\hat{\mu}$ and $\hat{\sigma}$. 
* The best-fit parameters $\hat{\mu}$ and $\hat{\sigma}$ with uncertainties. 
* From the MLE $\hat{\mu}$, derive an estimate of the muon velocity $v_\mu$ and $\beta_\mu = v_\mu / c$ where $c$ is the speed of light in vaccum. Do your results make sense when compared to expected the most probable muon momentum $\vec{p}_\mu$? If not, what could be possible reasons?

If you did more experiments, these should be analyzed in a similar fashion. 

In case you have questions, please discuss them with your teacher!
 