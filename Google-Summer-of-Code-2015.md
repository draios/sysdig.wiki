Google Summer of Code is a global program that offers student developers stipends to write code for various open source software projects. Through Google Summer of Code, accepted student applicants are paired with a mentor or mentors from the participating projects, thus gaining exposure to real-world software development scenarios and the opportunity for employment in areas related to their academic pursuits.

There are tons of amazing opportunities to have fun improving sysdig, from enhancing system event analysis and optimizations to designing cool visualizations.

Go through the list of ideas we put together and feel free to contact us at gsoc2015@sysdigcloud.com for more information or to suggest your own great project.


***


**Here are some ideas to get you started.**


## Your Own Idea

**Brief explanation**

Do you have an awesome idea to improve sysdig? Like some cool data analysis, or system events visualization, or even some hardcore optimizations? We love that! Get in touch with a mentor to discuss your idea.

**Expected result**

Something you really like and the community will love.

**Prerequisite Knowledge**

C++, operating system internals, anything else required by your project.

**Mentors**

Contact us at gsoc2015@sysdigcloud.com and we'll take it from there.


## System event query and visualization language

**Brief explanation**

Sysdig can gather a huge amount of data, and each piece of data comes with a variety of details. You need to manipulate the data, summarize it, break it down and put it on the screen to find the issue you were looking for.

The idea is to define a query and visualization language that sysdig interprets to control event capture, manipulate the resulting data and then present it in a useful way.  Here is a hint:

```
show time series of cpu by process where proc.name is top
```
 
**Expected result**

A language that expresses a strategy sysdig can use to collect data and visualize it. Sysdig should be able to parse an expression, collect events and output data to be used by systop or a UI application.

**Prerequisite Knowledge**

C++

**Mentors**

Loris Degioanni (loris@sysdigcloud.com), Davide Schiera (davide@sysdigcloud.com)


## Color coding for systop

**Brief explanation**

Systop is a command line tool to visualize tables based on summaries of system events (e.g. table of top process by CPU, table of network connections, etc.).

The idea is to use colors and other graphical attributes to highlight values that are special (e.g. too high, too low). You can leave systop running on a big screen and as soon as you notice some red text, you'd better go and check it out!

**Expected result**

Configuration and implementation of color coding for systop.

**Prerequisite Knowledge**

C++

**Mentors**

Loris Degioanni (loris@sysdigcloud.com), Davide Schiera (davide@sysdigcloud.com)


## Network protocol parsing

**Brief explanation**

Sysdig processes data exchanged over a network channel. The data can be parsed to export details about protocol fields and state. For example, you could correlate which file is opened by a process to serve a database request or show a breakdown of CPU by torrent.

**Expected result**

You'll pick one or more network protocols and the goal is to export protocol details when you run `sysdig` on the command line.

**Prerequisite Knowledge**

C++, knowledge of your choice of network protocol

**Mentors**

Loris Degioanni (loris@sysdigcloud.com), Gianluca Borello (gianluca@sysdigcloud.com)


## Web interface

**Brief explanation**

In addition to sysdig output and systop visualizations, we want to export statistics and fine details in a web page with some cool visualizations like treemaps or connection graphs.

**Expected result**

An interactive web page to export sysdig data in a bunch of visualizations such as line charts, bar charts, treemaps, connection graphs, etc.

**Prerequisite Knowledge**

HTML, CSS, Javascript, d3.js

**Mentors**

Loris Degioanni (loris@sysdigcloud.com), Davide Schiera (davide@sysdigcloud.com)


## Sysdiff

**Brief explanation**

A powerful technique when troubleshooting issues in a system is to compare the current state with a reference one. The idea is to add support for diffs of capture files and visualize the differences in a intuitive way. The result can be exported on the standard command line or with systop or even a web interface.

**Expected result**

Implementation of a diff engine to compare capture files and export the result to one of the available outputs (command line, systop, web interface).

**Prerequisite Knowledge**

C++ and web technologies (HTML, CSS, Javascript) if the output will go on a web page.

**Mentors**

Loris Degioanni (loris@sysdigcloud.com), Davide Schiera (davide@sysdigcloud.com)


## Windows/Mac port of sysdig

**Brief explanation**

The idea is simple: Support system event capturing on a Windows or Mac machine. The result is huge: Millions of users would analyze Windows or Mac system internals.

**Expected result**

You can pick Windows or Mac and the result will be running `sysdig` on the command line to capture and show system events.

**Prerequisite Knowledge**

C++, a bit of operating system internals.

**Mentors**

Loris Degioanni (loris@sysdigcloud.com), Gianluca Borello (gianluca@sysdigcloud.com)


## Indexing

**Brief explanation**

Short captures can easily have millions of events. Opening the capture file for analysis would require quite a bit of time.

The idea is to come up with an indexing system that can optimize data extraction to populate a systop visualization. Imagine a 1-hour capture file of 5 GB, imagine showing the processes that loaded the CPU the most in 1 second.

**Expected result**

On-the-fly indexing as well as post-processing indexing to allow systop to export data in a fraction of the time required today.

**Prerequisite Knowledge**

C++

**Mentors**

Loris Degioanni (loris@sysdigcloud.com), Gianluca Borello (gianluca@sysdigcloud.com)


## Stack traces visualization (or systack)

**Brief explanation**

Where is your CPU spending so much time? What functions are called and by whom?

The idea is to evaluate the feasibility of performing stack trace inspection and to report statistics.

**Expected result**

[A picture instead of a 1,000 words](http://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html)

**Prerequisite Knowledge**

C++ and web technologies for the chart (HTML, d3.js)

**Mentors**

Gianluca Borello (gianluca@sysdigcloud.com), Davide Schiera (davide@sysdigcloud.com)