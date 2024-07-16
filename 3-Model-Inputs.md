# Intro

This page gives an overview of the key model input fields on the networks and SE Data.

Note that all field descriptions provided below are also included in the model files themselves. Hover over the fields to see this info as pop-up help.

# Highways

These are the fields used by the model to determine capacities, free-flow speeds, and other important information about the highway network.

Field | Description
-- | --
DOTClass | DOT-defined functional class. Not used by the model, but useful for   summary metrics.
HCMType | Type of roadway as defined by the HCM.Used for capacity, freeflow speed, and vdf parameters.
PostedSpeed | Posted Speed
HCMMedian | Median type
DTWB | Which access modes can use the link. D: Drive T: Transit W: Walk B: Bike
HOV | HOV status
TollType | "Free" (no toll), "HOT", or "Toll"
TollRate | Toll rate ($/mi) to use the link
AB_LANEAM | Forward # of Lanes in the AM Period
BA_LANEAM | Reverse # of Lanes in the AM Period
AB_LANEPM | Forward # of Lanes in the PM period
BA_LANEPM | Reverse # of Lanes in the PM period
AB_LANEOP | Forward # of Lanes in the off-peak
BA_LANEOP | Reverse # of Lanes in the off-peak
WalkSpeed | Set to 2.5 mph by default (if null. Use this field to increase walk speed   to represent features like side walks, safer travel areas, etc.
BikeSpeed | Set to 12 mph by default (if null). Use this field to increase bike speed   to represent features like protected bike lanes.
CountID | Count Station ID
DailyCount | Daily Count Volume
Screenline | Which screenline (if any) the count belongs to
p1ID | Project ID referenced by RoadwayProjectList.csv. When a project ID is included in a scenario csv file, the p1 project field attributes are used instead of the base attributes.


# Transit Routes

Fields used by the model to build transit networks.

Field | Description
-- | --
Mode | 4: Local Bus 5: Express Bus 1 6: Express Bus 2 7: Rail
Fare | Average fare cost for route. Accounts for discounts from monthly passes   and employer reimbursement.
AMHeadway | Headway in the AM period
PMHeadway | Headway in the PM period
OPHeadway | Headway in the off-peak
ProjID | This project ID is referenced by the TransitProjectList.csv in the   scenario folder and determines which routes are\|in each scenario.

# Transit Stops

Stop fields used by the model to build transit networks.

Field | Description
-- | --
dwell_on | Dwell time (seconds) spent boarding at each stop
dwell_off | Dwell time (seconds) spent alighting at each stop


# Socioeconomic Data




Field | Description
-- | --
OccupiedHH | Households. Occupied Housing Units as defined by Census
Population | Population living in households
GroupQuarterPopulation | Population living in group quarters. Only dorm GQ are captured in this   field.
Median_Inc | Median income
Pct_Worker | % of HH population that work
Pct_Child | % of HH population that are children
Pct_Senior | % of HH population that are seniors
HR | Hotel Rooms
RC | Resort Condos
K12Enrollment | Enrollment in grades K-12
UnivGQ | 1 if this is a university group quarter, null otherwise
UnivTAZ | TAZ of the university associated wth this group quarter
University | Univesity name associated with this group quarter
UnivEnrollment | Enrollment in universities
OtherEnrollment | Community colleges, hair stylist instutes, etc.
Emp_Agriculture | EMP_NAICS_11
Emp_Manufacturing | EMP_NAICS_21 + EMP_NAICS_31-33
Emp_Wholesale | EMP_NAICS_42
Emp_Retail | EMP_NAICS_44-45
Emp_TransportConstruction | EMP_NAICS_23+EMP_NAICS_22+EMP_NAICS_48-49+EMP_NAICS_56
Emp_FinanceRealEstate | EMP_NAICS_51-55
Emp_Education | EMP_NAICS_61
Emp_HealthCare | EMP_NAICS_62
Emp_Services | EMP_NAICS_71-72 (except hotel) + EMP_NAICS_81
Emp_Public | EMP_NAICS_92 (except military)
Emp_Hotel | EMP_NAICS_721
Emp_Military | EMP_NAICS_928110
VisArrivalsWork | Special Generator. Daily visitor arrivals for work purposes. Currently,   this is just the convention center.
VisArrivalsRec | Special Generator. Monthly visits from visitors in May 2023.   https://www.hawaiitourismauthority.org/research/symphony-dashboards/ Used to capture trip attractions that aren't related to employment.
ParkingSpaces | Number of paid parking spaces
ParkingCost | Hourly parking cost in dollars
FreeParkingSpaces | Number of free parking spaces
AirportTrips | Daily passengers (boarding + alighting) at the airport.   https://www.transtats.bts.gov/airports.asp



