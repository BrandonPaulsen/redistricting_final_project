Louisiana 2024 General Election (November 5) Precinct Boundaries and Election Results

## RDH Date Retrieval
03/02/25

## Sources
Election Results (November 5th) from Louisiana Secretary of State (https://voterportal.sos.la.gov/static/2024-11-05). Please note that absentee and provisional votes reported at the parish level have been allocated to precincts based on each precinct's share of precinct-level votes within the parish for each candidate.

Precinct boundaries (December 31, 2024) from Louisiana Secretary of State (https://redist.legis.la.gov/default_ShapeFiles2020) 

## Notes on Field Names:
Columns reporting votes generally follow the pattern: 
One example is:
G16PREDCLI
The first character is G for a general election, P for a primary, S for a special, and R for a runoff.
Characters 2 and 3 are the year of the election.*
Characters 4-6 represent the office type (see list below).
Character 7 represents the party of the candidate.
Characters 8-10 are the first three letters of the candidate's last name.

Office Codes Used:
A# - Amendment
PRE - President
CON## - US Congress

Party Codes Used:
D - Democratic
L - Libertarian
N - No Party
O - Other
R - Republican


## Fields:
Field Name Description                                                                                                            
UNIQUE_ID  Unique ID for each precinct                                                                                            
COUNTYFP   County FIP identifier                                                                                                  
Parish     Parish Name                                                                                                            
NAME20     Precinct Name
GEOID20    Precinct Identifier
G24A1NO    NO-:-CA No. 1 (Act No. 408, 2024 - HB 300) -- Provides relative to federal proceeds from alternative energy production 
G24A1YES   YES-:-CA No. 1 (Act No. 408, 2024 - HB 300) -- Provides relative to federal proceeds from alternative energy production
G24PREDHAR Kamala D. Harris, Tim Walz Democratic (DEM)-:-Presidential Electors                                                    
G24PRELOLI Chase Oliver, Mike ter Maat Libertarian (LBT)-:-Presidential Electors                                                  
G24PREOCRU Claudia de la Cruz, Karina Garcia Socialism and Liberation (OTHER)-:-Presidential Electors                             
G24PREOFRU Rachele Fruit, Dennis Richter Socialist Workers Party (OTHER)-:-Presidential Electors                                  
G24PREOKEN Robert F. Kennedy, Jr., Nicole Shanahan We The People (OTHER)-:-Presidential Electors                                  
G24PREOPRE Mattie Preston, Shannel Conner Godliness, Truth, Justice (OTHER)-:-Presidential Electors                               
G24PREOSON Peter Sonski, Lauren Onak American Solidarity Party (OTHER)-:-Presidential Electors                                    
G24PREOSTE Jill Stein, Ajamu Baraka Green (GRN)-:-Presidential Electors                                                           
G24PREOTER Randall Terry, Stephen Broden Constitution Party (OTHER)-:-Presidential Electors                                       
G24PREOWES Cornel West, Melina Abdullah Justice For All (OTHER)-:-Presidential Electors                                           
G24PRERTRU Donald J. Trump, "JD" Vance Republican (REP)-:-Presidential Electors                                                   
GCON01DMAN Mel Manuel (DEM)-:-U. S. Representative -- 1st Congressional District                                                  
GCON01NHYE J. "Frankie" Hyers (NOPTY)-:-U. S. Representative -- 1st Congressional District                                        
GCON01RARR Randall Arrington (REP)-:-U. S. Representative -- 1st Congressional District                                           
GCON01RSCA Steve Scalise (REP)-:-U. S. Representative -- 1st Congressional District                                               
GCON01RSHA Ross Shales (REP)-:-U. S. Representative -- 1st Congressional District                                                 
GCON02DCAR Troy A. Carter, Sr. (DEM)-:-U. S. Representative -- 2nd Congressional District                                         
GCON02DDAV Devin Davis (DEM)-:-U. S. Representative -- 2nd Congressional District                                                 
GCON02RGRA Devin Lance Graham (REP)-:-U. S. Representative -- 2nd Congressional District                                          
GCON02RLYN Christy Lynch (REP)-:-U. S. Representative -- 2nd Congressional District                                               
GCON02RPER Shondrell Perrilloux (REP)-:-U. S. Representative -- 2nd Congressional District                                        
GCON03DGON Priscilla Gonzalez (DEM)-:-U. S. Representative -- 3rd Congressional District                                          
GCON03DSUM Sadi Summerlin (DEM)-:-U. S. Representative -- 3rd Congressional District                                              
GCON03RHIG Clay Higgins (REP)-:-U. S. Representative -- 3rd Congressional District                                                
GCON03RJOH "Xan" John (REP)-:-U. S. Representative -- 3rd Congressional District                                                  
GCON04RJOH "Mike" Johnson (REP)-:-U. S. Representative -- 4th Congressional District                                              
GCON04RMOR Joshua Morott (REP)-:-U. S. Representative -- 4th Congressional District                                               
GCON05DVAL Michael Vallien, Jr. (DEM)-:-U. S. Representative -- 5th Congressional District                                        
GCON05RLET Julia Letlow (REP)-:-U. S. Representative -- 5th Congressional District                                                
GCON05RMEN M.V. "Vinny" Mendoza (REP)-:-U. S. Representative -- 5th Congressional District                                        
GCON06DAND Quentin Anthony Anderson (DEM)-:-U. S. Representative -- 6th Congressional District                                    
GCON06DFIE Cleo Fields (DEM)-:-U. S. Representative -- 6th Congressional District                                                 
GCON06DJON Wilken Jones, Jr. (DEM)-:-U. S. Representative -- 6th Congressional District                                           
GCON06DWIL Peter Williams (DEM)-:-U. S. Representative -- 6th Congressional District                                              
GCON06RGUI Elbert Guillory (REP)-:-U. S. Representative -- 6th Congressional District                                             
                                                                                       
***la_2024_gen_cong_prec***
CONG_DIST  Congressional District
             

## Notes
Absentee and provisional votes reported at the parish level were allocated to precincts based on each precinct's share of precinct-level votes within the parish for each candidate.

For each contest, candidate votes totals were summed and checked against statewide vote totals on the Louisiana Secretary of State website. They matched in all instances.

"Alpha precincts", which are used to report election results but do not represent physical areas were combined in the following parishes: Ascension, Assumption, Bossier, East Baton Rouge, Lafourche, Rapides, St. Charles, and Terrebonne.

The precinct boundary and election results are split across two different files. The "_all_" file contains all the election results joined to precinct boundaries, but does not account for the congressional district-precinct splits identified in processing and as such, does not contain district assignments. The "_cong_" file contains congressional results at the most granular units for which data is available. The only precinct containing a split across congressional districts is Avoyelles-:-4-2A, which is split by Congressional districts 5 and 6.


## Processing Steps
Please direct questions related to processing this dataset to info@redistrictingdatahub.org.
