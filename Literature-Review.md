Streaming Benchmarks
* [Benchmarking Streaming Computation Engines at Yahoo!](http://yahooeng.tumblr.com/post/135321837876/benchmarking-streaming-computation-engines-at): A comparison of Storm, Flink, and Spark on a common sequence of operations.

Important Resources
* [A collection of links for streaming algorithms and data structures](https://gist.github.com/debasishg/8172796): A Gist of good resources to look through.

Potential applications for streaming algorithms
* [SEEDB: Automatically Generating Query Visualizations](http://db.csail.mit.edu/pubs/p1581-vartak.pdf): Automatically finds interesting relationships in a relational database by comparing histograms of conditional distributions to their unconditional distributions to find large differences. Uses Earth Mover's distance to compute histogram differences.

Anomaly Detection
* [Streaming Anomaly Detection Using Randomized Matrix Sketching](http://www.cse.psu.edu/%7Ekasivisw/randsketch.pdf) - Hao Huang, Shiva Kasiviswanathan, General Electric Global Research
* [Unsupervised Feature Selection on Data Streams](https://www.bnl.gov/isd/documents/89130.pdf) - Hao Huang
* [Real-Time Anomaly Detection with Spark ML and Akka](https://spark-summit.org/eu-2015/events/real-time-anomaly-detection-with-spark-ml-and-akka/) - Spark Summit 2015.

Data Sketches
* [Data Sketches: Fast, Approximate Analysis of Big Data](http://yahooeng.tumblr.com/post/135390948446/data-sketches): Yahoo Engineering blog article about data sketches, the problems they solve, and a Java library called [DataSketch](http://datasketches.github.io/docs/KeyFeatures.html).
* [Sketch Techniques for Approximate Query Processing - Graham Cormode](http://dimacs.rutgers.edu/~graham/pubs/papers/sk.pdf): A good review paper for sketch techniques
* [Probabilistic Counting Algorithms for Data Base Applications](http://db.cs.berkeley.edu/cs286/papers/flajoletmartin-jcss1985.pdf): Seminal paper on sketching
* [Sketch Equations](https://github.com/DataSketches/DataSketches.github.io/blob/master/docs/SketchEquations.pdf): Fundamentals of the math behind sketches, including the statistical theory of guaranteed estimation error bounds.
* [Yahoo overview of sketching](http://datasketches.github.io/docs/TheChallenge.html): Introduces the intuition, math, and solutions to sketch problems.

Bloom Filters

Minhash/Locality Sensitive Hashing

Competitive Online Algorithms
* [The Design of Competitive Online Algorithms via a Primal–Dual Approach](http://www.tau.ac.il/~nivb/download/pd-survey.pdf) - Niv Buchbinder and Joseph (Seffi) Naor1. 
* [Near Optimal Online Algorithms and Fast Approximation Algorithms for Resource Allocation Problems](http://research.microsoft.com/en-us/um/people/nikdev/pubs/GWLfull.pdf) - Research paper on competitive online algorithms.