
## Files in this project
- data.csv - The data (Name, Age, Score, City)
- analysis.py - Python code that calculates average score
Name,Age,City,Score
Javilla,19,Kampala,90
John,22,Entebbe,75
Mary,20,Jinja,85
Alex,21,Kampala,68
Sarah,23,Mbarara,95
data = [
    {"Name": "Javilla", "Age": 18, "Score": 92, "City": "Kampala"},
    {"Name": "Sarah", "Age": 19, "Score": 88, "City": "Entebbe"},
    {"Name": "David", "Age": 20, "Score": 75, "City": "Jinja"},
    {"Name": "Grace", "Age": 18, "Score": 95, "City": "Kampala"},
    {"Name": "John", "Age": 21, "Score": 80, "City": "Mbarara"},
]

scores = [p["Score"] for p in data]
print("Total people:", len(data))
print("Average Score:", sum(scores) / len(scores))
print("Highest Score:", max(scores))
print("Top Student:", max(data, key=lambda x: x["Score"])["Name"])

- ## Results
- Total people: 5
- Average Score: 82.6
- Highest Score: 95 (Sarah)
- Lowest Score: 68 (Alex)
- Average Age: 21
- Top Student: Sarah from Entebbe
