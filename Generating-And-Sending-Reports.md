Now we can generate and send links using sendreports command.
_python manage.py sendreports BlockReport --from=2017-06-01  --to=2018-03-31 filepath_
Here we can use optional arguments, --dry for dry running the CSV file without sending the SMS. And --skip for skipping the line when any line crash. 
If 2nd line crash then we can run the command --skip=3.
The first arguments listed below:
1. report_type (required) : DistrictReport, DistrictReportSummarized, BlockReport, BlockReportSummarized, ClusterReport, ClusterReportSummarized, GPMathContestReport, GPMathContestReportSummarized, SchoolReport, SchoolReportSummarized
2. from (required): This is a from date of data gathering. format - YYYY-MM-DD
to (required): This is a to date of data gathering. format - YYYY-MM-DD
3. filepath (required) : the location of csv file
4. skip (optional) : give integer value to resume the brocken iteration 
5. dry (otional) : for dry running the commands    

## CSV formats  for contact list
1. District level : First Name, Last Name, Mobile Number, role, district_name
2. Block level: First Name, Last Name, Mobile Number, role, block_name, district_name
3. Cluster level : First Name, Last Name, role, Mobile Number, cluster_name, block_name, district_name
4. School level : First Name, Last Name, Mobile Number, role, school_code, School Name, cluster_name, block_name, district_name
5. GP level : First Name, Last Name, Mobile Number, role, gp_code, gp_name, block_name, district_name

### Role
1. CRPS
1. HMS
1. BRP
1. BEO
1. AKSHARA STAFF
1. DDPI
1. DIET
Please make sure the roles doesn't have any spelling mistakes.




