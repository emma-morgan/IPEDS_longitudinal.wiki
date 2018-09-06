This page will teach you what you need to create a peer file compatible with the IPEDS peer generator. While it's easy to create a custom peer group with the IPEDS Data Center's peer group generator, this IPEDS Longitudinal Trends Generator Project requires peer groups to be in a very specific format with columns for UNITID and Institution Name clearly labeled in a .csv.

### Option 1: Generate and export a list of Comparison Institutions using the IPEDS Data Center ###
The IPEDS Data Center allows users to create lists of Comparison Institutions based on institutions characters such as sector, Carnegie Classification, institution size, and geographic region. Follow the instructions listed on the site to create your peer group. You will have the option to export your group as a .uid file. To create a peer list compatible with this project, open the .uid file with Excel (or a similar program) and convert text to columns using "|" as the delimiter. This should give you a table with 4 columns containing the following data:
1. UNITID
2. Institution Name
3. City
4. State

Unless you need them in your final data file. remove the "City" and "State" columns. Insert column names for "UNITID" and "Institution Name".

### Option 2: Generate a list of Comparison Institution using IPEDS Data Center "Compare Institutions"
This is a similar project, but avoids the hassle of cleaning your .uid comparison list. Use the "Compare Institutions" option in the IPEDS Data Center and create your list of institutions using the options available. EZGroups is recommended. Once you have your list, continue to "Select Variables" select any one variable to continue. You will be presented with a series of questions. It is important that you include both Institution name and UnitID. Choose to download your data in comma separated format.

Once you have downloaded your data, remove the selected variable (3rd column). You should be left with only 2 columns: "UnitID" and "Institution Name". Save this as your peer file. You are now ready for the next step in compiling longitudinal IPEDS Peer Comparison files!