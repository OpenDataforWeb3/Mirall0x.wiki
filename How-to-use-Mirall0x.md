Hey, nice to see you here!

# how to use Mirall0x?
For a tutorial, check this video: 


[<img src="https://cdn.loom.com/sessions/thumbnails/1d4af7c2cdb64cc7bae0de4f8ae494dc-with-play.gif">](https://www.loom.com/share/1d4af7c2cdb64cc7bae0de4f8ae494dc)
 
### THE CSV FILE
Your cvs must have at least the columns explained below, ‘None’ values are accepted in all of them. Notice thatMirall0x is case sensitive, so don’t use capital letters on the column names:  

* `title` : title of project that will be analyzed ( projects names)   
* `website`: project website  
* `github_project_url` :  project main repo, bear in mind that if the url is for an organization page or other type of github page the calculations will not work. The github_activity_lego that do the analysis needs the ‘owner’ of the repo and the ‘repo_name’ , example: https://github.com/OpenDataforWeb3/Mirall0x  
* `recipient` : is the address that will receive the funds from the round   

![image](https://github.com/OpenDataforWeb3/Mirall0x/assets/25551810/40092f21-a931-46ed-a4b0-5e828401b612)
 
  
### PARAMETERS 
`Round start or round subscription date` : Input a date, respecting the format “yyyy-mm-dd” (there is no need to write the quotes). This date can be the date  when your round was made public , started or other date that you think is important to compare the projects too.   

`Chain to check the recipient wallet address behavior` : choose on which chain you would like to get behavior information about that wallet ( right now the lego checks the ‘age’ , in the future there will be more behavior and multiple chain options, check the roadmap) 

![image](https://github.com/OpenDataforWeb3/Mirall0x/assets/25551810/c8ac2c3b-60ae-46de-971e-13df1ab84deb)


### WEIGHTING THE LEGOS 

Input the weight for each lego ( verification) from -3 to 3, given your understanding of the importance of each analysis.   
Remember: 
* The final score represents how trustworth a project is, so positive weights means trustfull behavior, therefore positive scores, and vice-versa.   
* **Don’t leave any weight as ‘0’!** This score is given to behaviors that could not be checked given lack of information, for example, projects that do not have github repositories or websites.  

![image](https://github.com/OpenDataforWeb3/Mirall0x/assets/25551810/6c8bf17c-7182-472f-8dac-ef22f36c3902)
  
  
### VISUALIZE AND COMPARE PROJECTS  

The plot helps you to understand projects in relation with o other ones and identify, without need of filters , the riskier and more trustworthy one. Use this information as you like , we suggest always making other verifications but starting by the most suspectful ones.   
Use the mouse to navigate on the plot, each dot represents a project. When hovering the mouse you will see the scores for each project asset ( ‘website’, github repo, wallet) behavior.

![image](https://github.com/OpenDataforWeb3/Mirall0x/assets/25551810/ab615e89-e9d6-4bc6-8211-3983a0bbad9d)
   
The colors are used , together with the score axis to show better vs worse ranked projects. Low score projects are in dark blue.  
This information will be available by the end of the dataframe displayed on the “PROJECT INFORMATIONS AND SCORES’  section. There will be columns with the dates, difference between these dates and the imputed date by you , scores and a general score.   
This dataframe can be downloaded using the ‘DOWNLOAD RESULTS’  button.  

Any other question, please reach to us on our [discord](https://discord.gg/Ujy25x8e)









