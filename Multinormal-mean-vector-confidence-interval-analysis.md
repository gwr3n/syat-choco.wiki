Consider the following dataset

<table>
<tr>
<th>Group 1</th><th>Group 2</th><th>Group 3</th>
</tr>
<tr><td>3.57329</td><td>9.83132</td><td>9.80335</td></tr>
<tr><td>6.5655</td><td>9.7379</td><td>8.79726</td></tr>
<tr><td>-2.06033</td><td>6.6339</td><td>13.6045</td></tr>
<tr><td>0.469477</td><td>8.20049</td><td>9.4932</td></tr>
<tr><td>3.05632</td><td>7.19737</td><td>8.50685</td></tr>
<tr><td>5.54063</td><td>9.19586</td><td>9.22433</td></tr>
</table>

We are interested in determining confidence intervals for group means and, possibly, test hypotheses investigating relations among these mean values, e.g. "mean of group 1 is different than mean fo group 2."

A classical way to accomplish this task is to use ANOVA. An ANOVA table for the above datase is shown below.

<table>
<tr><td>ANOVA<td></tr>
<tr><th>DF</th><th>SumOfSq</th><th>MeanSq</th><th>F-Ratio</th><th>p-value</th></tr>
<tr><td>Model</td><td>2</td><td>166.387</td><td>83.1935</td><td>16.0089</td><td>0.000189984</td></tr>
<tr><td>Error</td><td>15</td><td>77.9505</td><td>5.1967</td></tr>
<tr><td>Total</td><td>17</td><td>244.337</td></tr>
<tr><td>Means</td></tr>
<tr><td>Overall</td><td>7.07618</td></tr>
<tr><td>Group 1</td><td>2.85748</td></tr>
<tr><td>Group 2</td><td>8.46614</td></tr>
<tr><td>Group 3</td><td>9.90492</td></tr>
</table>

