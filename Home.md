# NaPKE Wiki

Welcome to NaPKE Wiki! Here we will present complete results, the data used in the experiments and other tips for the usability of the methods and the source code of the experiments.

## Data

Preview and access to the data will be provided here!

## Results

Here we will present two tables of average and standard deviation of the hits@k metric. The first table will follow the same rule as the one in the paper: k value from 1 to 50, incrementing with multiples of 5 and choosing the k that achieves an average of 0.50 or higher at any point. The second table will show results aiming where: the k value from 1 to 5 achieves an average of 0.20 or higher at any point. With that we aim to show the different capabilities of the methods of positioning the correct value in the first positions of the sorted list.

**Table 1**

Results table for extracting: chemical compound (C), bioactivity (B), specie (S), collection site (L), and isolation type (T). Performance metric with the average and standard deviation of the metric hits@k and k is respectively: 50, 5, 50, 10, and 1. The highest averages and lowest standard deviations for each extraction are bold.

`<style type="text/css">`
`.tg  {border-collapse:collapse;border-spacing:0;}`
`.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;`
  `overflow:hidden;padding:10px 5px;word-break:normal;}`
`.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;`
  `font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}`
`.tg .tg-c3ow{border-color:inherit;text-align:center;vertical-align:top}`
`.tg .tg-7btt{border-color:inherit;font-weight:bold;text-align:center;vertical-align:top}`
`.tg .tg-uzvj{border-color:inherit;font-weight:bold;text-align:center;vertical-align:middle}`
`</style>`
<table class="tg">
<thead>
  <tr>
    <th class="tg-7btt">Property</th>
    <th class="tg-7btt">Evaluation Stage</th>
    <th class="tg-7btt">DeepWalk</th>
    <th class="tg-7btt">Node2vec</th>
    <th class="tg-7btt">Metapath2Vec</th>
    <th class="tg-7btt">EPHEN</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-uzvj" rowspan="4">C</td>
    <td class="tg-7btt">1st</td>
    <td class="tg-c3ow">0.08 ± <span style="font-weight:bold">0.01</span></td>
    <td class="tg-c3ow">0.08 ± <span style="font-weight:bold">0.01</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.10</span> ± <span style="font-weight:bold">0.01</span></td>
    <td class="tg-c3ow">0.09 ± <span style="font-weight:bold">0.01</span></td>
  </tr>
  <tr>
    <td class="tg-7btt">2nd</td>
    <td class="tg-c3ow">0.01 ± <span style="font-weight:bold">0.01</span></td>
    <td class="tg-c3ow">0.00 ± <span style="font-weight:bold">0.01</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.08 </span>± 0.02</td>
    <td class="tg-c3ow">0.02 ± <span style="font-weight:bold">0.01</span></td>
  </tr>
  <tr>
    <td class="tg-7btt">3rd</td>
    <td class="tg-c3ow">0.01 ± <span style="font-weight:bold">0.01</span></td>
    <td class="tg-c3ow">0.01 ± <span style="font-weight:bold">0.01</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.09</span> ± 0.03</td>
    <td class="tg-c3ow">0.03 ± 0.02</td>
  </tr>
  <tr>
    <td class="tg-7btt">4th</td>
    <td class="tg-c3ow">0.00 ± <span style="font-weight:bold">0.00</span></td>
    <td class="tg-c3ow">0.00 ± <span style="font-weight:bold">0.00</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.20</span> ± 0.05</td>
    <td class="tg-c3ow">0.04 ± 0.05</td>
  </tr>
  <tr>
    <td class="tg-uzvj" rowspan="4">B</td>
    <td class="tg-7btt">1st</td>
    <td class="tg-c3ow">0.41 ± 0.08</td>
    <td class="tg-c3ow">0.41 ± 0.07</td>
    <td class="tg-c3ow">0.27 ± <span style="font-weight:bold">0.03</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.55 </span>± 0.06</td>
  </tr>
  <tr>
    <td class="tg-7btt">2nd</td>
    <td class="tg-c3ow">0.12 ± <span style="font-weight:bold">0.02</span></td>
    <td class="tg-c3ow">0.07 ± 0.03</td>
    <td class="tg-c3ow">0.17 ± 0.06</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.57</span> ± 0.07</td>
  </tr>
  <tr>
    <td class="tg-7btt">3rd</td>
    <td class="tg-c3ow">0.10 ± <span style="font-weight:bold">0.03</span></td>
    <td class="tg-c3ow">0.03 ± <span style="font-weight:bold">0.03</span></td>
    <td class="tg-c3ow">0.13 ± 0.04</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.60</span> ± 0.08</td>
  </tr>
  <tr>
    <td class="tg-7btt">4th</td>
    <td class="tg-c3ow">0.07 ± 0.04</td>
    <td class="tg-c3ow">0.03 ± <span style="font-weight:bold">0.03</span></td>
    <td class="tg-c3ow">0.12 ± 0.06</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.64 </span>± 0.07</td>
  </tr>
  <tr>
    <td class="tg-uzvj" rowspan="4">S</td>
    <td class="tg-7btt">1st</td>
    <td class="tg-c3ow">0.37 ± 0.04</td>
    <td class="tg-c3ow">0.36 ± 0.04</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.40 </span>±<span style="font-weight:bold"> 0.03</span></td>
    <td class="tg-c3ow">0.36 ± 0.04</td>
  </tr>
  <tr>
    <td class="tg-7btt">2nd</td>
    <td class="tg-c3ow">0.24 ± <span style="font-weight:bold">0.03</span></td>
    <td class="tg-c3ow">0.22 ± <span style="font-weight:bold">0.03</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.41</span> ± 0.06</td>
    <td class="tg-c3ow">0.24 ± <span style="font-weight:bold">0.03</span></td>
  </tr>
  <tr>
    <td class="tg-7btt">3rd</td>
    <td class="tg-c3ow">0.27 ± 0.07</td>
    <td class="tg-c3ow">0.25 ± 0.06</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.42</span> ± <span style="font-weight:bold">0.04</span></td>
    <td class="tg-c3ow">0.29 ± 0.07</td>
  </tr>
  <tr>
    <td class="tg-7btt">4th</td>
    <td class="tg-c3ow">0.25 ± 0.10</td>
    <td class="tg-c3ow">0.24 ± 0.07</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.44</span> ± 0.12</td>
    <td class="tg-c3ow">0.30 ± <span style="font-weight:bold">0.06</span></td>
  </tr>
  <tr>
    <td class="tg-uzvj" rowspan="4">L</td>
    <td class="tg-7btt">1st</td>
    <td class="tg-c3ow">0.29 ± 0.05</td>
    <td class="tg-c3ow">0.27 ± 0.06</td>
    <td class="tg-c3ow">0.21 ± <span style="font-weight:bold">0.04</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.37</span> ± 0.05</td>
  </tr>
  <tr>
    <td class="tg-7btt">2nd</td>
    <td class="tg-c3ow">0.19 ± 0.04</td>
    <td class="tg-c3ow">0.14 ± 0.04</td>
    <td class="tg-c3ow">0.23 ± <span style="font-weight:bold">0.02</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.40</span> ± 0.06</td>
  </tr>
  <tr>
    <td class="tg-7btt">3rd</td>
    <td class="tg-c3ow">0.14 ± 0.04</td>
    <td class="tg-c3ow">0.11 ± <span style="font-weight:bold">0.04</span></td>
    <td class="tg-c3ow">0.23 ± 0.05</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.41</span> ± 0.07</td>
  </tr>
  <tr>
    <td class="tg-7btt">4th</td>
    <td class="tg-c3ow">0.12 ± 0.06</td>
    <td class="tg-c3ow">0.11 ± <span style="font-weight:bold">0.05</span></td>
    <td class="tg-c3ow">0.19 ± 0.08</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.42</span> ± <span style="font-weight:bold">0.05</span></td>
  </tr>
  <tr>
    <td class="tg-uzvj" rowspan="4">T</td>
    <td class="tg-7btt">1st</td>
    <td class="tg-c3ow">0.25 ± 0.09</td>
    <td class="tg-c3ow">0.10 ± 0.05</td>
    <td class="tg-c3ow">0.28 ± <span style="font-weight:bold">0.04</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.71</span> ± <span style="font-weight:bold">0.04</span></td>
  </tr>
  <tr>
    <td class="tg-7btt">2nd</td>
    <td class="tg-c3ow">0.14 ± 0.08</td>
    <td class="tg-c3ow">0.07 ± <span style="font-weight:bold">0.06</span></td>
    <td class="tg-c3ow">0.22 ± 0.08</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.66</span> ± 0.10</td>
  </tr>
  <tr>
    <td class="tg-7btt">3rd</td>
    <td class="tg-c3ow">0.14 ± 0.09</td>
    <td class="tg-c3ow">0.05 ± <span style="font-weight:bold">0.04</span></td>
    <td class="tg-c3ow">0.19 ± <span style="font-weight:bold">0.04</span></td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.75</span> ± 0.10</td>
  </tr>
  <tr>
    <td class="tg-7btt">4th</td>
    <td class="tg-c3ow">0.09 ± 0.05</td>
    <td class="tg-c3ow">0.01 ± <span style="font-weight:bold">0.02</span></td>
    <td class="tg-c3ow">0.19 ± 0.06</td>
    <td class="tg-c3ow"><span style="font-weight:bold">0.75</span> ± 0.11</td>
  </tr>
</tbody>
</table>

**Table 2**

Results table for extracting: chemical compound (C), bioactivity (B), specie (S), collection site (L), and isolation type (T). Performance metric with the average and standard deviation of the metric hits@k and k is respectively: -, -, -, -, and 1. The highest averages and lowest standard deviations for each extraction are bold.