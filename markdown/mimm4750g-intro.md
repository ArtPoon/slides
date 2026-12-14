# MBI 4750B
## Introduction
![](https://imgs.xkcd.com/comics/university_website.png)

---

# Course description

* Instructor and course coordinator:
  * Dr. Art Poon (apoon42@uwo.ca)
  * Office hours by appointment (arrange by e-mail!)
* Teaching assistant:
  * Jonathan Wang

---

# Evaluation

<br/>

| Assessment | Deadline | Weight |
|----|---|---|
| Computing lab assignments | 11:59pm same day | 30% |
| Midterm | February 11, 2027 | 30% |
| Final exam | To be determined | 30% |
| Quizzes and participation | Ongoing | 10% |

* Each unit has a required reading and quiz.  You are strongly encouraged to do these *before* the lectures for that unit!
* <b>New this year</b>: We have switched from a term project (essay) format to written exams to mitigate AI misuse.

---

# Computing labs
* Wednesdays (9:30am - 11:20am)
* **You are expected to attend all labs!**  Labs without in-person attendance will not be graded.
* Lab assignments are due at midnight of the same day.
* Two assignments with the lowest grades will be dropped to accommodate missed labs due to unexpected circumstances.

---

# Course policy on AI

* Use of AI tools for lab assignments is <u>prohibited</u>.
  * Your user account on the server will be audited for evidence of AI use.
  * Assignments with insufficient evidence of independent work will receive a zero grade.
* Our learning objectives are for you to <u>understand</u>:
  * which tools are right for a problem
  * what are the underlying assumptions
  * how to validate, interpret and act on the results

---

# Issues with AI

<div style="display: flex; align-items: center; justify-content: space-around;">
  <div class="panel" style="background-color: #eff;">
  <h4>Cognitive off-loading</h4>
  <img src="https://upload.wikimedia.org/wikipedia/commons/4/4d/Mind_brain.png" height="150px" style="border: 0px; padding: 1ex;">
  Students using AI tools tended to finish assignments faster but scored 15% to 20% lower on exams<a href="https://scale.stanford.edu/ai/repository/generative-ai-learning-penalty-evidence-chinese-secondary-education"><sup>1,</sup></a><a href="https://arxiv.org/abs/2601.20245"><sup>2,</sup></a><a href="https://arxiv.org/abs/2604.04721"><sup>3</sup></a>.
  </div>
  <div class="panel" style="background-color: #fef;">
  <h4>Exploitation of human labour</h4>
  <img src="https://upload.wikimedia.org/wikipedia/commons/e/e5/North_South_divide_%28expanded%29.png" height="100px" style="border: 0px; padding: 1ex;">
  Generative AI models were refined by outsourcing reinforcement learning tasks to underpaid labourers in the Global South<a href="https://repository.essex.ac.uk/38858/"><sup>4,</sup></a><a href="https://www.elgaronline.com/edcollchap/book/9781035338764/chapter10.xml"><sup>5,</sup></a><a href="https://time.com/6247678/openai-chatgpt-kenya-workers/"><sup>6</sup></a></a>.
  </div>
  <div class="panel" style="background-color: #ffe;">
  <h4>Environmental impacts</h4>
  <img src="https://upload.wikimedia.org/wikipedia/commons/4/43/Anti-AI_march_in_Edinburgh%2C_14_November_2026_%284%29.jpg">
  Data centers had an energy footprint of 189 million tonnes of CO<sub>2</sub> and 4.5 trillion liters of water in 2025<a href="https://unu.edu/sites/default/files/2026-10/UNU-INWEH-Report-The_Env_Cost_of_AI-2026.pdf"><sup>7</sup></a>
  and drive unsustainable mining of lithium and cobalt<a href="https://www.nature.com/articles/d41586-026-04017-8?WT.ec_id=NATURE-202612"><sup>8</sup></a>.
  </div>
  <div class="panel"  style="background-color: #eef;">
  <h4>Inaccurate outputs</h4>
  LLMs can generate misleading or false information.
  This may occur if the prompt is ambiguous or incorrect, if the training data are outdated, or by 'hallucination'.
  </div>
</div>

<small>
Image sources: <a href="https://commons.wikimedia.org/wiki/File:Mind_brain.png">Illustration of the brain as a computational system</a> (CC0); <a href="https://commons.wikimedia.org/wiki/File:North_South_divide_(expanded).png">edited version of North South divide</a> (CC0); <a href="https://commons.wikimedia.org/wiki/File:Anti-AI_march_in_Edinburgh,_14_November_2026_(4).jpg">anti-AI march in Edinburgh, Nov 14, 2026</a> (CC-BY-SA 4.0).
</small>

---

# Course AI statement

* No generative AI tools were used in the development and updating of materials for this course.
* The lecture slides are manually written in Markdown, HTML, CSS and JavaScript.  
  * All source revisions from the last seven years can be viewed at the open [GitHub repository](https://github.com/ArtPoon/slides).
  * Images are credited to sources.
* Python and R scripts in the labs were written by me.

---

# "I'm worried about coding"

* This course has no prerequisites in computer science.
* **You will not have to write any of your own code.**
* *However*, you will need to become comfortable with the [command line interface](https://en.wikipedia.org/wiki/Command-line_interface).
* Reviewing the [introduction to UNIX](https://westernu.brightspace.com/d2l/le/lessons/232226/topics/4036550) is *strongly recommended*.

<img src="https://imgs.xkcd.com/comics/tar.png" height="150px">

---

# The course server

* A server funded by the UWO SSC's [Science Student Donation](https://www.uwo.ca/sci/counselling/procedures/science_student_donation.html) initiative.
  * Two AMD EPYC 64-core CPUs
  * 1.5 TB of RAM
  * Running Linux (Ubuntu 24.04)
* Access is restricted to students enrolled in MBI courses.
* Usage is monitored!  You may **not** use this server for any tasks unrelated to this course.

---

# What is bioinformatics?

* Bioinformatics is the use of computers to manage and analyze biological data.
  * Driven by unprecedented amount of data produced by the Human Genome Project.
* New lab technologies can produce overwhelming amounts of data.
  * *e.g.*, a NextSeq 2000 benchtop system can produce about six human genomes (assuming 30x coverage) in less than 48 hours.
* Much of bioinformatics concerns genetic sequence data, although there are other important domains (structural data, imaging data).

---

# Bioinformatics and infectious disease

* Infectious diseases (viruses, bacteria, and single-celled eukaryotes) are often characterized by sequence alone.
* We can learn a lot about an infection by comparing its sequence to other sequences.
* We can reconstruct a tree that connects sequences to their common ancestors back in time.
  * Trees can be used to learn about the origin and spread of an infectious disease.

---

Early findings on the rapid global spread of SARS-CoV-2 (left) and estimated rate of evolution (right)

<img src="/img/rambaut-virological.png" height=500/>

<small>
Image credit: Andrew Rambaut (2020) <a href="https://virological.org/t/phylodynamic-analysis-176-genomes-6-mar-2020/356">Phylogenetic analysis of nCoV-2019 genomes</a>.  https://virological.org
</small>

---

# Public databases

<table>
  <tr>
    <td style="font-size: 20pt;">
      <ul>
      <li>Bioinformatics is about managing and extracting information from data.</li>
      <li>There is an enormous amount of publicly available sequence data from infectious diseases.</li>
      <li><i>e.g.,</i> currently over 17 million SARS-CoV-2 genome sequences in the GISAID database.</li>
      </ul>
    </td>
    <td width="45%">
      <img src="/img/gisaid.svg" width="500px"/>
      <br/>
      Number of new SARS-CoV-2 genomes deposited in the GISAID database per week.
    </td>
  </tr>
</table>

<small>
Image source: Own work. Data from obtained from https://gisaid.org.
</small>

---

# Command line interface (CLI)

* The CLI is a text-based method of issuing directives to a computer.
* Simple programs can be combined by the user in unlimited ways to perform complex tasks.
* Most bioinformatic methods must be run using the CLI.
  * Developing a graphical user interface (GUI) is a time-consuming process.
* High-performance computing systems are usually accessed remotely over a network using a CLI.
  * *e.g.*, Compute Canada, Amazon Web Services (AWS).

---

# UNIX-like operating systems

* UNIX is an OS that was developed for remote computing on a shared system.
* GNU/Linux is an open-source re-implementation of UNIX.
  * About 62% of servers around the world run GNU/Linux.
  * About 45% of mobile phones use Android/Linux.
  * There are many distributions of GNU/Linux including [Ubuntu](https://ubuntu.com/), [Fedora](https://fedoraproject.org/) and [Arch Linux](https://archlinux.org/).
* Don't forget to complete the Unit 1 readings and quiz!

---

<section data-background="#333" style="color:white">

<h1 style="color:white">Key points</h1>


* Bioinformatics plays an essential role in our understanding of &mdash; and our ability to manage and treat &mdash; infectious diseases.
* This course will teach you to use DNA sequences to reconstruct how an epidemic has spread and adapted to new hosts.
* Most bioinformatics is performed with a command-line interface.
* Please do the Unit 1 readings, *especially* if you haven't taken MBI 3100A!

</section>