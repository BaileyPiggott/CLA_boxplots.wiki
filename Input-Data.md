This is a description of the data files used in this project.

__Consenting CLA+ Data.csv__  
This is the all the information, including CLA scores, subscores, and answers for consenting students that wrote the CLA.  
Columns used in the code:
<table>
<tr>
<td>studentid</td>
<td>class</td>
<td>score_total</td>
<td>major_primary</td>
<td>semester</td>
<td>plan</td>
<td>course</td>
<td>score_pt</td>
<td>score_sr</td>
<td>time_pt</td>
<td>effort_pt</td>
</tr>
</table>

A column of the student's subject was added after merging with class lists:

__DRAMA 100 Class List.csv, PSYC 100 Class List.csv, PHYSICS 104 Class List.csv, DRAMA 200 Class List.csv, PSYC 203 Class List.csv, PHYS 239 Class List.csv__  

Just need ```studentid``` column in order to merge with CLA scores and create data frames for each program.

__Engineering Student Info.csv__  
Engineering student numbers and their disciplines. Need ```studentid``` and ```year``` columns to merge with _Consenting CLA Data_ to separate engineering students into their disciplines.

__LOAC CLA Unpaired.csv__      
All CLA scores. The only data used from this set is first year eng phys scores, because there were no 2nd year eng phys scores to match to.  
Columns used:

<table>
<tr>
<td>studentid</td>
<td>course</td>
<td>discipline</td>
<td>score_total</td>
<td>semester</td>
<td>project_year</td>
<td>time_pt</td>
<td>effort_pt</td>
</tr>
</table>