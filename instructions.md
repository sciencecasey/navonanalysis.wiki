# Welcome to the Pilot Navon Analysis wiki!

If you're in this wiki, you're probably coming into Feusner lab to complete the analysis. Well done! Let me walk you through it. 

The first thing to do is download the repository, or go onto my old computer where you can find the project here: /Users/casey/Desktop/navonanalysis-master/Analysis/RO1_Analysis_recodeforBIDs.Rproj

*If you're environment isn't clear, now is a good time to do so by clicking the broom icon in the top right of R Studio*

Secondly, you'll want to make sure that the paths in the .r scripts are correct.  Each script starts by defining the number of subjects and sessions as well as the path for outputs, inputs, and sometimes derivatives as well.  Make sure each of these is correct.

Once correct, start to run through the script.  If a subject is labeled wrong or you need to add a column, this will be under the header ```#### DATASET SPECIFIC ### ``` .  If the .csv we import needs to be corrected, follow the commands in one of these to modify for the particpant's .csv you need to modify in order to create the first dataframe. 

The output is also already formatting into Markdown for RPubs.  Feel free to make any modifications you need or reach out if you have questions.   