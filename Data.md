## Source

The data used in this Web application are publicly available and can be found [here](https://data.brno.cz/en/dataset/?id=data-mobilnich-operatoru-pritomne-obyvatelstvo).

It was made available by an unnamed mobile operator.

This data represents the number of people present in the Brno region (Czech republic) in basic residential units. It was captured in September and October of 2016, and the number of users is the average number of mobile users captured during a workday/weekend during this period. The data is a .csv file with the format specified bellow.

## Data format

#### [ZSJ_CODE];[HOUR];[WORKDAY/WEEKEND];[USERS]

**ZSJ_CODE** - Basic residential unit code ([Základní sidelní jednotka](https://sk.wikipedia.org/wiki/Z%C3%A1kladn%C3%A1_s%C3%ADdeln%C3%A1_jednotka)) - the code of the residential area

**HOUR** - number in the range [6-23] - describes during which hour of the day was the number of users captured

**WORKDAY/WEEKEND** - describes whether this data was captured during a workday or the weekend

**USERS** - average numbers of mobile users present at the particular hour 

Each individual basic residential unit has 36 entries in the source data. Each entry represents one hour from 6-23:00 during a workday or weekend.
