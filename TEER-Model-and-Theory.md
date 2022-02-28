Here is a complete version of this theory: [documentation](file:///C:/Users/mike/Documents/GitHub/Felxi-TEER/docs/_build/html/index.html)

![](https://github.com/mdanderson03/Felxi-TEER/blob/11124297eae28fc72f78af3b5448df1af65e0caa/passive%20diffusion.png)

The typical use of TEER is with transwells. In these, monolayers of cells are formed and ions can passively diffuse through the gaps between cells. 

![](https://github.com/mdanderson03/Felxi-TEER/blob/11124297eae28fc72f78af3b5448df1af65e0caa/passive%20diffusion2.png)

Lets start forming a model on this. So if a gap has a tight junction formed, it blocks the ion from going through it. If it lacks a tight junction, then the ion can go on through. Lets translate that into a simple electrical circuit model.

![](https://github.com/mdanderson03/Felxi-TEER/blob/11124297eae28fc72f78af3b5448df1af65e0caa/passive%20diffusion3.png)

So we replace tight junctions with open circuits and given gaps restrict the rate that charged particles can pass through the monolayer, lets say they are  resistors. So **tight junctions = open circuit** and **gaps = resistors**

**Ohm’s Law**
1. 𝑉=𝐼∗𝑅

**Parallel Resistance Equivalency**

2. 𝑅_𝑒𝑞=1/(1/𝑅_1 +1/𝑅_2 +1/𝑅_3 +…𝑛𝑢𝑚𝑏𝑒𝑟 𝑜𝑓 𝑔𝑎𝑝𝑠)

3. 𝑅_1≈𝑅_2≈𝑅_3≈𝑅_𝐺
4. 𝑅_𝑒𝑞=1/(1/𝑅_𝐺 ∗𝑛𝑢𝑚𝑏𝑒𝑟 𝑜𝑓 𝑔𝑎𝑝𝑠)=𝑅_𝐺/𝑁_𝐺 
5. 𝑋=𝑁_𝑇𝐽+𝑁_𝐺→𝑁_𝐺=𝑋−𝑁_𝑇𝐽
6. 𝑅_𝑒𝑞=𝑅_𝐺/(𝑋∗(1−𝑁_𝑇𝐽/𝑋))→(𝑅_𝑒𝑞∗𝑋)/𝑅_𝐺 =1/(1−𝑁_𝑇𝐽/𝑋)≈1+𝑁_𝑇𝐽/𝑋→**𝑵_𝑻𝑱∝𝑹_𝒆𝒒**


