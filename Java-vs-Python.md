<h3>Preview</h3>
As we mentioned, we did this project in java previously and you can find it <a href="https://github.com/noamv2/Directed-Graphs">here</a>
<br>
in this section, we will review our performance in both versions and try to <br> 
provide explanations to causes for the Differences. but first, we will present our results.

<h3>Java vs Python</h3>
<p>
Generally, a code written in python is excepted to run slower than the same code in java. <br>
This is not a "feeling" but a fact and you can find it in official python <a href="https://github.com/noamv2/Directed-Graphs">Documentations </a>as well as many other places. <br>

</p>

<h3>Java times</h3>

The running time of the algorithms in java:<br><br>
![times](https://github.com/noamv2/Directed-Graphs/blob/master/pics/javaT.jpeg) <be>

<

We gave the tsp its table since we want to test several cases 
![pic](https://github.com/noamv2/Directed-Graphs/blob/master/pics/rJavaTsp.jpeg)

<h3>Python times</h3>

The running time of the algorithms in java:<br><br>
![pic](https://github.com/noamv2/Directed-Graphs/blob/master/pics/pyT.jpeg)<br>

Here as well we gave the Tsp its own table <br>
![pic](https://github.com/noamv2/Directed-Graphs/blob/master/pics/ptsp.jpeg)<br>


<h3>Comparasion</h3>
It's easy to notice that the java implementation beat python in any test. Since we <br> implemented the graphs and algorithms the same in both languages, we can attribute this difference to the relative slowness of python. <br>
For example, in both implementations, we are heavily using arrays and their counterparts in python - list. However, List is known 
to perform poorly when operating on a large data set (<i>e.g<i>: a graph with 100,000 nodes), which often occurred during our tests.

<h3> Computer Specs</h3>
<strong>OS: </strong> Windowns 11 <br>
<strong>Prossesor: </strong> Interl Core(TM) i7 -10610U CPU @ 1.80GHZ <br>
<strong>Ram: 16GB</strong> <br>
<strong>Generation: </strong> 10th<br>