Date: 2026-09-14  
Topic: Introduction  
Content: getting information about the course and creating an Excel spreadsheet about the history of success with banana bread baking. Class content as github creation and usage along with course outline information.  
Date,Quantity,# bannanas,edible,type,cinnamon (tsp)  
2020,6,3,1,Loaf,0  
2020-03,6,3,1,Loaf,0  
2020-05-12,6,3,1,Loaf,0  
2022-05-13,6,3,1,Loaf,0  
2025-08-20,17,3,1,muffin,1  
2026-01-13,18,0,0,muffin,1   
2026-01-14,18,3,1,muffin,0  
2026-02-13,18,0,0,muffin,1  
2026-03-08,18,3,1,muffin,1  
2026-08-28,23,4,1,muffin,1  
2026-09-17,24,3,1,muffin,0  
comments: Some difficulty I had was expressing dates when I was unsure of them. I elected to keep the same format but omit the date specifics with year being the only truly necessary one. 
A second isssue I seem to have is with the formatting rules of github and how it presents itself outside of editing mode, however it seems putting 2 spaces after each line causes the next to appear on a different line  ParkClassification_KoboToolbox

Date: 2026-09-21  
Topic: Kobotoolbox  
Content: You can create a new section by clicking on new and uploading an Excel spreadsheet  
It can be previewed by clicking the eye in the top right corner  
When using Excel, it uses fields with predetermined layouts, which help with formatting, such as geopoint, adding geolocation aspects, as well as a map interface to interact with  
The name seems to be the thing that determines question content or display, with the label then commonly being the same text; however, it is only a label.  The results of a possible form for my PDAP is in the images folder under


Date: 2026-10-3   
Topic: GIS  
Content: There was no coding involved in the GIS workshop; it was instead just about adding layers based on data points, ranging from river outlines, mapping outlining, clipping, and overlapping, with its general notes held in the log file.
Also, due to the different machine, no files were saved, and instead an image of the Ontario outline along with the rivers is in the image folder. For the gravestone, many of the areas seemed unclear on how the designation should be done with 
things like culture, and certain tombstone labelling being too restrictive. For example, my partner Nick and I for the taskof classifying the top of the gravestone were unable to reach a consensus on the type of headstone due to some damage being present


2 gravestone   
Denomination ??    
Condition sound but disabled   
Condition incruption  mainly legible   
Materials  granite    
kerbs none    
Table and chest none     
crosses none   
Headstone  slightly curved top?    
wall monument none    
Sculpture none    
Text “in loving memory of Elizabeth Cumming wife of Issac Brouse Died July 25 1932 AE 74 yrs  Issac Brouse died July 25 1932 AE 193 yrs   
Text panel shape 8100     
Definition technique flat surface    
Sans serif font      

Overall, the LiDAR was not effective at detecting fine details during scanning. However, the grave was slightly visible in terms of shape during the
first scan, with the time spent scanning around not appearing to have additional impact for the few moments. I was unable to use the more in 
depth laser scanner on the gravestone shards, but the results were influenced by light, with a darker area providing clearer readings.

The measurements couldn't be done, but it seemed to follow the process of using a compass to establish a direction for mapping purposes and using the angle from that direction to plot distance to points of interest.


Date: 2026-10-05     
Topic: Google collab  
Content:  Initial information  was geometry context and earliest date however context was just numbers. There was also grave information and comments to describe locations      
the line of code "linlithgow_map1 = linlithgow_burials.plot(column='EARLIEST_DATE', categorical = True, cmap='Accent', figsize=(15, 8), legend = True);" seems to use the geometry variable to create a map  
The site suggests swapping variables around; however, the variable type seems a bit unclear, along with the shortened names, making it hard to guess what they do or what the word may mean such as autumn meaning anything from  
being found in autumn or that being the season of the burial.  
It seems to be a coding language that doesnt use a print statement and just uses the name itself.  
linlithgow_burials.loc[linlithgow_burials['LATEST_DATE']<1400] means from the linlithglow file its selecting the rows (loc) under column name latest date which are before the latest date of 1400. More options are capable by putting boolean operators beside each condition
The burials usually had males and females together, likely indicating the family or relatives were buried together (as in one place, not all at once).
infant_burials = linlithgow_burials.loc[linlithgow_burials['AGE_AT_DEATH'].isin(['INFANT (0-5)'])]    infant_burials.groupby('GRAVE_SHAPE').count()    this code can be used to do math on the results of a search.
pre1500_both= pre1500.loc[pre1500['context'].isin([195,189]) = specific selection using the primary key conetxt. In this instance the pre1500 is a dataset that the code is checking from
Note: We were not able to use the measurements for the graveyard, only the Lidar machine.
It also seems to not handle being put into VS code very well and may need Jupyter notebook, first the issue was with installing the correct aspects, activating a virtual enviornment, then using full filenames including type within file calls.
The majority of its code is in PDAP_Mappinf_attempt.py


Date: 2026-11-02     
Topic: R
Note: all written code are done through functions rather than the full language. It also seems to follow a similar idea to Haskell, as things like options can be set without being included in the same function call.
Exercise 1:
notable commands (mean, summary (all combined), addmargins (makes a xtabs into clear table), barplot,   
data and view from the archdata and RcmdrMisc libraries displays the information in a table format with the type displayed above each column entry for easy reading and clarity.
it seems to draw from the column
Interestingly, it seems to follow an array-type style with entries of teh data having a break in each line for easier awareneess for formatting with labelling at what index each line starts on with 12 index's per row.
the command print can be replicated by simply having brackets on the outside of the entire command on the line.
It also seems to use the shorthand function commands in which you repeatedly run a function on a array and throw the results into a variable ((DP_CT <- xtabs(~Name+Blade.Sh, DartPoints)))
The dataset of Mesolithic unfortunately uses shorthand for all variables/column variables / collumn vairbles.
It seems difficult to discern between warning and failure ("Warning message in chisq.test(PitHouses$Orient, PitHouses$Form, correct = FALSE):")
Exercise 2:
Context_ID,Context_Type,Description,Earliest_Date_Year,Earliest_Date_Era,Latest_Date_Year,Latest_Date_Era,Date_Type,Phase_ID,Phase_Name,Group_ID,Group_Name,Sub-Group_ID,Sub-Group_Name,Relationship_Type,Related_Context_ID,Temporal_Conflict,Is_Redundant
"2","fill","hole",,"CE",,"CE","","","","","","","",,,false,
"1 AND 4","layer","",,"CE",,"CE","","","","","","","","above","2",false,false
"7","layer","",,"CE",,"CE","","","","","","","","filled_by","2",false,false
"9 AND 10","layer","",,"CE",,"CE","","","","","","","","below","7",false,false
"3","layer","",,"CE",,"CE","","","","","","","","sealed_by","2",false,false
"12 AND 11","layer","",,"CE",,"CE","","","","","","","","below","9 AND 10",false,false
with the context of 1 and 4 are top layers, 3 was just below and was moved over after a pit of 2 was dug. Its possible that 7 was originally 2 and they swapped the placed while digging down as 7 was tossed to the side.
everything else is simply below. Upon viewing the other diagrams and their setups, it occurs to me that this is not a time-based graph but geographical. Originally, I assumed somthing like fill was that a certain dated layer was filled into this hole, or somthing was moved, and a different layer filled it in. 
But instead its goegrpahical as in layout.

2. The outcome seems to be like this because it seems to be going down by layers with a structure of hole, then sides, then displacement, and then bottom of that hole. It then goes horizontally and down along that hole afterwards.
5 and 6 both happen below the 4th layer so it treats that as a reason for diverging into 2 branches. The right branch is filled with fills since they are distinct layers that supposedly can't occur naturally, so must have been a pit, then filled, with different layers.
It then uses 15 as a close of the branches with 16 to show 15 and 16 are the same layer even if seperated by the fills.

3. the first link seems to show layers from a horizontal perspective. I would say the labelling has chosen to go a bit much into detail. I feel that putting too much detail takes away from the geographic info the drawing is meant to represent, even if it depicts the artifacts beneath. Providing alegen which coudl then link to a actual discussion or text of the image would prove much more clear and visialluy ad geiogrphically sensible to look at.
Using the basic Harris matrix shows this well, but I suppose it does take away from high-level details like quality of the ground since the descriptions aren't immediately viewable as the names.
For the second site, GPR means ground-penetrating radar. This implies to me that this might also be depth-related. However, without that information, I just assumed it was a normal map, so I don't see how this is a valid example of phasing. Instead, somthing like the topographical effect used during a GIS might be valid, with slightly different gradients of gray showing elevation or depth to accurately display the GPR values.
for the third one. It is a very good point to align the matrix result symmetrically; however, I can't help but feel that the encompassing layers lack the same quality, as they are below any unique aspects within themself. This is pretty concerning for the layering which seems to seperate individualaspects from their values inside for the "Example of separate Phases numbered on a matrix, with explicit start and end dates recorded in an associated data table"


Date: 2026-11-08    
Topic: AI 
Note: all written code are done through functions rather than the full language. It also seems to follow a similar idea to Haskell, as things like options can be set without being included in the same function call.
Exercise 1: It can be a bit difficult to determine the loss effect. While the lower the value is, the better and it indicates improvement over time, it's hard to tell whether that applies only to the same article of text or if it is another option. I noticed after observing 2/3 outcomes result in a higher loss value after the first instance is recorded.
It's a very unique idea to be able to reverse the concept of classification to create the most generalized outcome. I can also cewrtainly attest to the use of riddle like speech used when provided into more casual approaches (when adjusting the prefix).  
Exercise 2:
Version1: I attempted to doa outside vs inside image class aspect. However my entire outside dataset was night based and I had a limited beige wall inside dataset. Given my current circumstance, my blue walls seemed to have influenced the model to only consider my current room to be outside as well. 
Version2: I was unable to get the program to find the images.zip file. I managed to resolve this by adding a 
from google.colab import files
uploaded = files.upload()
so that I could select the files to upload allowing me to continue after also renaimg the imported zip file. This then led to the issue of not being able to find the llm_clip thorugh the link. However using the link I found that the path remains alrgely the same however the python version has changed which breaks the link to get to the file to edit. However It also seems that following that path through leads to a folder which seems to imply the file may not be under that name anymore. It also does not seem to be the cli.py either as
It seems it's supposed to be here:/usr/local/lib/python3.13/dist-packages, but there are no files directly called llm-clip and instead folders like lllm-clip-0.1.dist-info. But in the entry_points.txt it has the line clip = llm_clip, so perhaps the true file is actually called clip though that would cont match the METADATA file. Unofrtunately In the end I could not find the file


Date: 2026-11-30
Topic: games
SCENES = {
    "entryway": {
        "text": "You walk into the entrance of the Billings Bridge Estate.",
        "choices": [
            [1, "Go into the graveyard", "graveyard"],
            [2, "Go right to a picnic table with a scanner and tombstone on it", "scanning_area"],
        ],
    },
    "graveyard": {
        "text": "A series of 7 tombs stand in a line.",
        "choices": [
            [1, "Go back to the entryway", "entryway"],
            [2, "Measure the distance between the graves", "prominent_graves"],
        ],
    },
    "prominent_graves": {
        "text": "A wooden bridge crosses the rushing river.",
        "choices": [
            [1, "Go back to the entryway", "entryway"],
            [2, "Go to the scanning area", "scanning_area"],
        ],
    },
    "scanning_area": {
        "text": "A wooden bridge crosses the rushing river.",
        "choices": [
            [1, "Go back to the entryway", "entryway"],
            [2, "Go north down an ominous clearing", "ominous"],
        ],
    },
    "ominous": {
        "text": "A wooden bridge crosses the rushing river.",
        "choices": [
            [1, "Go back to the scanning area", "scanning_area"],
            [2, "Take an ornament", "ominous"],
        ],
    },
}


def action_effect(location, choice_num, actions_done):
    if location == "entryway":
        print("There is nothing to do here except leave, but you gotta do stuff first.")
    elif (choice_num!=2):
        print("there is no time for doing somthing that cant be done")
    elif location == "graveyard":
        if choice_num == 2:
            print("You measure the distance between the 7 tombs.")
            actions_done["measured_graves"] = True
        else:
            print("There is nothing to do here except leave, but you gotta do stuff first.")
    elif location == "ominous":
        if choice_num == 2:
            print("You take an ornament from the twine rabbit. This is truly the most ominous things you could do")
            actions_done["took_ornament"] = True
        else:
            print("There is a rabbit made out of twine. It is rather ominous, with plenty of ornaments hung upon it.")


def main():
    location = "entryway"
    actions_done = {
        "measured_graves": False,
        "took_ornament": False,
        "measured_many_graves": False,
    }
    print("You must visit each area to collect certain things to be able to leave.")

    while True:
        scene = SCENES[location]
        print("\n" + scene["text"])
        for num, label, _ in scene["choices"]:
            print(f"{num}. {label}")

        user_input = input("> ").strip()
        if user_input.lower() in ("q", "quit"):
            break

        if(user_input == "done"):
            print(actions_done)
            continue

        if not user_input.isdigit():
            print("Please enter a valid choice number.")
            continue

        choice_num = int(user_input)
        selected = next((c for c in scene["choices"] if c[0] == choice_num), None)
        if not selected:
            print("Invalid choice.")
            continue

        action_effect(location, choice_num, actions_done)
        location = selected[2]


if __name__ == "__main__":
    main()
____________________________
Alternate Idea
Putting a room randomization apthway through Knossos where each direction is randomized to visit a random room unless you answer a certain riddle like define a labrys or you find Ariadne's thread.
