# BDTT Lab: Programs 3 to 10 (Cloudera QuickStart VM)

Run "Terminal:" sections in the normal terminal, and "Hive:" or "HBase shell:" sections inside that shell.
Do not type the prompt itself. Paste in the VM terminal with Ctrl+Shift+V.

---

## Program 3: Hive Temperature Analysis

Terminal:

cd /home/cloudera
cat > temperature.txt <<'EOF'
2023 35
2023 36
2023 34
2024 38
2024 40
2024 37
EOF
hive

Hive:

CREATE DATABASE IF NOT EXISTS WeatherDB;
USE WeatherDB;
CREATE TABLE IF NOT EXISTS Temperature (temp_year INT, temp_value INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ' ';
LOAD DATA LOCAL INPATH '/home/cloudera/temperature.txt' OVERWRITE INTO TABLE Temperature;
SELECT * FROM Temperature;
SELECT temp_year, AVG(temp_value) AS average_temperature FROM Temperature GROUP BY temp_year;
SELECT temp_year, MAX(temp_value) AS maximum_temperature, MIN(temp_value) AS minimum_temperature
FROM Temperature GROUP BY temp_year;
SELECT temp_year, AVG(temp_value), MAX(temp_value), MIN(temp_value)
FROM Temperature GROUP BY temp_year ORDER BY temp_year;
INSERT OVERWRITE DIRECTORY '/home/cloudera/weather_output'
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'
SELECT temp_year, AVG(temp_value), MAX(temp_value), MIN(temp_value)
FROM Temperature GROUP BY temp_year ORDER BY temp_year;
EXIT;

Terminal:

hdfs dfs -ls /home/cloudera/weather_output
hdfs dfs -cat /home/cloudera/weather_output/*

---

## Program 4: Hive College Database

Terminal:

cd /home/cloudera
cat > student.txt <<'EOF'
24CS001 Arun AI_DS 3 8.75
24CS002 Bhavana AI_DS 3 8.42
24CS003 Charan CSE 3 9.10
24CS004 Deepa ECE 3 8.68
24CS005 Farhan AIML 3 8.55
24CS006 Gokul MECH 3 7.95
24CS007 Harini CIVIL 3 8.30
24CS008 Ishaan EEE 3 8.80
24CS009 Keerthi ISE 3 8.60
24CS010 Lakshya CSE 3 9.25
EOF
hive

Hive:

CREATE DATABASE IF NOT EXISTS CollegeDB;
USE CollegeDB;
SHOW DATABASES;
CREATE TABLE IF NOT EXISTS Student (usn STRING, name STRING, department STRING, semester INT, cgpa FLOAT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ' ';
SHOW TABLES;
DESCRIBE Student;
LOAD DATA LOCAL INPATH '/home/cloudera/student.txt' OVERWRITE INTO TABLE Student;
SELECT * FROM Student;
SELECT name, cgpa FROM Student;
SELECT * FROM Student WHERE department='AI_DS';
SELECT * FROM Student ORDER BY cgpa DESC;
SELECT COUNT(*) FROM Student;
EXIT;

---

## Program 5: Hive Employee Database

Terminal:

cd /home/cloudera
mkdir -p EmployeeLab
cd EmployeeLab
cat > employee.txt <<'EOF'
101 Arun IT 55000
102 Bhavana HR 45000
103 Charan Finance 60000
104 Deepa IT 70000
105 Farhan Marketing 48000
EOF
hive

Hive:

SHOW DATABASES;
CREATE TABLE IF NOT EXISTS Employee (emp_id INT, name STRING, department STRING, salary INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ' ';
SHOW TABLES;
DESCRIBE Employee;
LOAD DATA LOCAL INPATH '/home/cloudera/EmployeeLab/employee.txt' OVERWRITE INTO TABLE Employee;
SELECT * FROM Employee;
SELECT * FROM Employee WHERE salary > 50000;
SELECT * FROM Employee WHERE department='IT';
SELECT COUNT(*) FROM Employee;
SELECT MAX(salary) FROM Employee;
SELECT AVG(salary) FROM Employee;
EXIT;

---

## Program 6: Hive Load and Store

Terminal:

cd /home/cloudera
mkdir -p HiveLoadStore
cd HiveLoadStore
cat > employee.csv <<'EOF'
101,Arun,IT,55000
102,Bhavana,HR,45000
103,Charan,Finance,60000
104,Deepa,IT,70000
105,Elena,HR,48000
EOF
hive

Hive:

SHOW DATABASES;
CREATE DATABASE IF NOT EXISTS LoadStoreDB;
USE LoadStoreDB;
CREATE TABLE IF NOT EXISTS Employee (emp_id INT, name STRING, department STRING, salary INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
SHOW TABLES;
LOAD DATA LOCAL INPATH '/home/cloudera/HiveLoadStore/employee.csv' OVERWRITE INTO TABLE Employee;
SELECT * FROM Employee;
SELECT * FROM Employee WHERE salary > 50000;
INSERT OVERWRITE DIRECTORY '/user/hive/employee_output'
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
SELECT * FROM Employee WHERE salary > 50000;
EXIT;

Terminal:

hdfs dfs -ls /user/hive/employee_output
hdfs dfs -cat /user/hive/employee_output/*

---

## Program 7: Hive Data Analysis

Terminal:

cd /home/cloudera
mkdir -p SportsHive
cd SportsHive
cat > sports.txt <<'EOF'
101 Arun Cricket 75
102 Bhavana Football 45
103 Charan Cricket 60
104 Deepa Hockey 80
105 Elena Football 55
EOF
hive

Hive:

SHOW DATABASES;
CREATE DATABASE IF NOT EXISTS SportsDB;
USE SportsDB;
CREATE TABLE IF NOT EXISTS Player (player_id INT, name STRING, sport STRING, score INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ' ';
SHOW TABLES;
DESCRIBE Player;
LOAD DATA LOCAL INPATH '/home/cloudera/SportsHive/sports.txt' OVERWRITE INTO TABLE Player;
SELECT * FROM Player;
SELECT * FROM Player WHERE score > 50;
SELECT sport, COUNT(*) FROM Player GROUP BY sport;
EXIT;

Terminal:

hive -e "USE SportsDB; SHOW TABLES;"

---

## Program 8: Spark Employee Analysis (Java)

1. Eclipse: create a Java Project, package and class, all named `EmployeeAnalysis`.
2. Build Path > Add External JARs: select `spark-assembly-1.6.0-cdh5.13.0-hadoop2.6.0.jar`
   (look in `/usr/lib/spark/lib` or `/usr/lib/spark/assembly`).
3. Paste this code:

package EmployeeAnalysis;

import org.apache.spark.SparkConf;
import org.apache.spark.api.java.JavaRDD;
import org.apache.spark.api.java.JavaSparkContext;
import org.apache.spark.api.java.function.Function;

public class EmployeeAnalysis {
    public static void main(String[] args) {
        SparkConf conf = new SparkConf().setAppName("Employee Analysis").setMaster("local[*]");
        JavaSparkContext sc = new JavaSparkContext(conf);
        JavaRDD<String> all = sc.textFile("file:///home/cloudera/employee.csv");

        JavaRDD<String> emp = all.filter(new Function<String, Boolean>() {
            public Boolean call(String x) {
                return !x.startsWith("emp_id") && x.split(",").length == 4;
            }
        });

        System.out.println("All employees:");
        for (String x : emp.collect()) System.out.println(x);

        System.out.println("Employees with salary > 50000:");
        JavaRDD<String> high = emp.filter(new Function<String, Boolean>() {
            public Boolean call(String x) {
                return Double.parseDouble(x.split(",")[3].trim()) > 50000;
            }
        });
        for (String x : high.collect()) System.out.println(x);

        System.out.println("IT department employees:");
        JavaRDD<String> it = emp.filter(new Function<String, Boolean>() {
            public Boolean call(String x) {
                return x.split(",")[2].equals("IT");
            }
        });
        for (String x : it.collect()) System.out.println(x);
        System.out.println("IT employee count=" + it.count());

        double max = 0, sum = 0;
        int count = 0;
        for (String x : emp.collect()) {
            double salary = Double.parseDouble(x.split(",")[3].trim());
            if (salary > max) max = salary;
            sum += salary;
            count++;
        }
        System.out.println("Total employees=" + count);
        System.out.println("Max salary=" + max);
        if (count > 0) System.out.println("Average salary=" + (sum / count));
        sc.stop();
    }
}

4. Export as JAR to `/home/cloudera/EmployeeAnalysis.jar`.
5. Terminal:

cd /home/cloudera
cat > employee.csv <<'EOF'
emp_id,name,department,salary
101,Arun,IT,55000
102,Bhavana,HR,45000
103,Charan,Finance,60000
104,Deepa,IT,70000
105,Farhan,Marketing,48000
106,Gokul,HR,52000
107,Harini,Finance,65000
108,Ishaan,IT,58000
109,Keerthi,Marketing,47000
110,Lakshya,IT,75000
EOF
spark-submit --class EmployeeAnalysis.EmployeeAnalysis EmployeeAnalysis.jar > Employee.txt
cat Employee.txt

---

## Program 9: Crop Production Visualization

Terminal:

cd /home/cloudera
cat > crop_production.csv <<'EOF'
State_Name,District_Name,Crop,Production
Karnataka,Mysore,Rice,250000
Tamil Nadu,Madurai,Wheat,180000
Andhra Pradesh,Guntur,Maize,320000
Kerala,Kochi,Coconut,150000
Maharashtra,Pune,Sugarcane,450000
Punjab,Amritsar,Wheat,380000
Haryana,Hisar,Rice,290000
Gujarat,Ahmedabad,Cotton,350000
Odisha,Cuttack,Rice,220000
Bihar,Patna,Maize,275000
Rajasthan,Jaipur,Bajra,410000
West Bengal,Kolkata,Rice,310000
Telangana,Hyderabad,Cotton,280000
Uttar Pradesh,Kanpur,Wheat,420000
Madhya Pradesh,Bhopal,Soybean,360000
EOF

cat > CropVisualization.py <<'EOF'
import csv

totals = {}
data = open("crop_production.csv", "r")
for row in csv.DictReader(data):
    try:
        value = float(row["Production"])
    except ValueError:
        continue
    totals[row["Crop"]] = totals.get(row["Crop"], 0) + value
data.close()

top = sorted(totals.items(), key=lambda x: x[1], reverse=True)[:10]

text = open("top_crops.txt", "w")
text.write("Top 10 Crops by Production\n")
for crop, value in top:
    line = "%s : %.2f" % (crop, value)
    print(line)
    text.write(line + "\n")
text.close()

chart = open("top_crops.html", "w")
chart.write("<html><body><h2>Top 10 Crops by Production</h2>")
chart.write("<svg width='1000' height='600'>")
y = 50
for crop, value in top:
    width = int(value / 2000)
    chart.write("<text x='10' y='%d'>%s</text>" % (y, crop))
    chart.write("<rect x='150' y='%d' width='%d' height='20'/>" % (y - 15, width))
    chart.write("<text x='%d' y='%d'>%.0f</text>" % (160 + width, y, value))
    y += 45
chart.write("</svg></body></html>")
chart.close()
print("Visualization completed.")
EOF

python CropVisualization.py
cat top_crops.txt

Open `/home/cloudera/top_crops.html` in the VM browser to see the chart.

---

## Program 10: Basic HBase Operations

Terminal:

hbase shell

HBase shell:

create 'Employee', 'info'
list
put 'Employee', '101', 'info:name', 'Arun'
put 'Employee', '101', 'info:department', 'IT'
put 'Employee', '101', 'info:salary', '55000'
put 'Employee', '102', 'info:name', 'Bhavana'
put 'Employee', '102', 'info:department', 'HR'
put 'Employee', '102', 'info:salary', '45000'
put 'Employee', '103', 'info:name', 'Charan'
put 'Employee', '103', 'info:department', 'Finance'
put 'Employee', '103', 'info:salary', '60000'
put 'Employee', '104', 'info:name', 'Deepa'
put 'Employee', '104', 'info:department', 'IT'
put 'Employee', '104', 'info:salary', '70000'
scan 'Employee'
get 'Employee', '103'
get 'Employee', '103', 'info:name'
describe 'Employee'
exit
