# How to prepare a geosurvey
The application can function as a **simple survey**, **geo-survey** (a combination of survey and digital maps) as well as a **survey of the spatial distribution of emotions** depending on the options selected.

Surveys need to be prepared in JSON format, with properly formatted header and question nodes. Every survey may contain an arbitrary number of questions, and there are no limitation on combining different question types in a single survey. The instructions on preparing a survey JSON are given below. 
First-time users are encouraged to start by modifying the sample surveys located in the '/backend/src/data/' folder.
Prepared survey JSON files may be uploaded to the server through the administration panel (/adminPanel) 'Add a new survey' section in the 'Survey management' tab. If the survey uses images, they may be uploaded separately via the 'Add an image to the survey' section in the 'Image management' tab . 



## Creating the .json file
### Beginning of the survey
Initially, set the following fields:
1. <font color="purple">"title"</font> - survey name (string)
2. <font color="purple">"description"</font> - survey description (string)
3. <font color="purple">"zoom"</font> - map zoom (number, scope: 0-18, 0 - min zoom, 18 - max zoom)
4. <font color="purple">"center"</font> - the point on which the map is centered (coordinates [latitude (number), longitude (number)])
5. <font color="purple">"mapUrl"</font> - map URL (URL, for example from mapbox)
6. (optional) <font color="purple">"mapAttribution"</font> - map attribution (for example, if the map provider requires it)
7. <font color="purple">"summary"</font> - true/false (boolean, true - if you want a summary/thanks to respondents after completing a survey/ false - otherwise)
8. (optional) <font color="purple">"summaryDetails"</font> - if you have selected "summary" as true, in "summaryDetails" you provide the details of the summary/thanks:
* (optional) <font color="purple">"generic"</font> - true/false (boolean, true - if you want generic thanks: "Thank you for completing the survey."/ false - otherwise)
* (optional) <font color="purple">"custom"</font> - custom thanks (string)
* (optional) <font color="purple">"pointsWithoutConditions"</font> - true/false (boolean, true - the score obtained will always be displayed/ false - otherwise)
* (optional) <font color="purple">"pointsAbovePercentage"</font> - the number of points above which the total score obtained will be displayed (number)
* (optional) <font color="purple">"percentageWithoutConditions"</font> - true/false (boolean, true - the number of percentage obtained will always be displayed/ false - otherwise)
* (optional) <font color="purple">"percentageAboveThreshold"</font> - the number of percentage of points above which the total percentage of points obtained will be displayed (number)
* (optional) <font color="purple">"categoriesDescriptionAboveThresholdPercentage"</font> - the number of percentages needed to display the description of the category in which the respondent scored the highest number of points (number)
* (optional) <font color="purple">"theBestCategorySummaryDescription"</font> - true/false (boolean, true - the description of the highest scored category will be displayed in the summary, false - otherwise)
* (optional) <font color="purple">"theBestCategoryPercentageDisplay"</font> - true/false (boolean, true - the highest percentage of all categories will be displayed in the summary, false - otherwise)
9. <font color="purple">"categories"</font> - true/false (boolean, true - if you want scores assigned in categories you specify/ false - otherwise)
10. <font color="purple">"categoriesNames"</font> - names of scoring categories (string [], names of scoring categories/ empty array if you don't want scoring categories)
11. (optional - if <font color="purple">"theBestCategorySummaryDescription"</font>: true) <font color="purple">"scoringCategoriesDescription"</font>
* <font color="purple">"name"</font> - category name
* <font color="purple">"theBestCategorySummaryDescription"</font>- the description that will appear in the summary if the user scores the most points in this category

11. <font color="purple">"questions"</font> - survey questions (described below)
**An example of survey settings:**
```json
{
    "id": 0,
    "title": "Sample survey",
    "description": "Survey showing how to create surveys",
    "zoom": 12,
    "center": [54.35, 18.64],
    "mapUrl": "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
    "summary": true,
    "summaryDetails": {
      "thanks": {
        "generic": true,
        "custom": "We are very grateful for your participation in this survey."
      },
      "points": {
        "pointsWithoutConditions": false,
        "pointsAbovePercentage": 50
      },
      "percentage" : {
        "percentageWithoutConditions": true,
        "percentageAboveThreshold": 50
      },
      "categories": {
        "categoriesDescriptionAboveThresholdPercentage": 50,
        "theBestCategorySummaryDescription": true
      }
    },
    "categories": true,
    "categoriesNames": ["Spatiality", "Navigation", "Observation"],
    "questions": [
```
### Types of questions
**Create questions by choosing their question type:**

* [Point;](#-point-type-question)
* [LineString;](#-linestring-type-question)
* [Polygon;](#-polygon-type-question)
* [Single choice;](#-single-choice-type-question)
* [Multiple choices;](#-multiple-choices-type-question)
* [Single image;](#-single-image-choice-type-question)
* [Multiple images;](#-multiple-images-choice-type-question)
* [Slider;](#-slider-type-question)
* [Table;](#-table-type-question)

---

#### <span id="point"></span> Point type question
1. <font color="purple">"id"</font> - question number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "Point")
3. <font color="purple">"question"</font> - question content (string)
4. <font color="purple">"type"</font> - GeoJSON type (string - "Point")
5. <font color="purple">"coordinates"</font> - coordinates of the good answer (coordinates [longitude! (number), latitude! (number)])
6. (optional) <font color="purple">"mapUrlForQuestion"</font> - link to the map, which will be used only in this question (example of a free one: https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png)
7. (optional) <font color="purple">"mapCenter"</font> - the point on which the map is centered only in this question (coordinates [latitude (number), longitude (number)])
8. (optional) <font color="purple">"mapZoom"</font> - map zoom only in this question (number, scope: 0-18, 0 - min zoom, 18 - max zoom)
9. <font color="purple">"answer"</font> - correct answer to the question
* (optional) <font color="purple">"acceptableDistance"</font> - the maximum distance [m] from the correct answer that will be scored, if not specified -> generic: 30 m (number)
* <font color="purple">"geometry"</font>:
  - <font color="purple">"type"</font>: Point (Point type)
  - <font color="purple">"coordinates"</font> - coordinates (number) of the good answer [<font color="red">longitude!, latitude!</font>]
10. (optional) <font color="purple">"scoringCategories"</font> - scoring categories (array):
* <font color="purple">"name"</font> - category name (string) 
* <font color="purple">"score"</font> - maximum number of points to be obtained in the category (number)
```json
      {
        "id": 1,
        "answerType": "Point",
        "question": "Select the building of the City Hall in Gdańsk.",
        "mapUrlForQuestion": "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
        "mapCenter": [52.114503, 19.423561],
        "mapZoom": 6.5,
        "answer": {
          "acceptableDistance": 50000,
          "geometry": {
            "type": "Point",
            "coordinates": [20.3832993, 53.7759825]
          },
          "scoringCategories": [
            {
              "name": "Spatiality",
              "score": 1
            },
            {
              "name": "Navigation",
              "score": 1
            },
            {
              "name": "Observation",
              "score": 0
            }
          ]
        }
      }
```

![image](https://github.com/markulaw/geo-survey/assets/62136542/15706ec2-c48f-4e53-84d6-3bb5fecd058a)

---

#### <span id="linestring"></span> LineString type question
1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "LineString")
3. <font color="purple">"question"</font> - question content (string)
4. (optional) <font color="purple">"mapUrlForQuestion"</font> - link to the map, which will be used only in this question (example of a free one: https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png)
5. (optional) <font color="purple">"mapCenter"</font> - the point on which the map is centered only in this question (coordinates [latitude (number), longitude (number)])
6. (optional) <font color="purple">"mapZoom"</font> - map zoom only in this question (number, scope: 0-18, 0 - min zoom, 18 - max zoom)
7. (optional) <font color="purple">"acceptableMin"</font> - the minimum percentage of hits on the polygon that will be scored (number)
8. <font color="purple">"type"</font> - GeoJSON type (string - "Polygon")
9. <font color="purple">"coordinates"</font> - coordinates of the good answer (coordinates (number) array - [ [longitude!, latitude!], [...] ] )
10. (optional) <font color="purple">"scoringCategories"</font> - as above
```json
      {
        "id": 2,
        "answerType": "LineString",
        "question": "Show the shortest route from City Hall to Forum Gdańsk.",
        "mapCenter": [52.114503, 19.423561],
        "mapZoom": 6.5,
        "answer": {
          "acceptableMin": 50,
          "geometry": {
            "type": "Polygon",
            "coordinates": [
              [
                [18.652961254119873, 54.348702855583035],
                [18.651373386383057, 54.34913433168772],
                [18.64781141281128, 54.34984094219094],
                [18.647468090057373, 54.35000352341927],
                [18.646620512008667, 54.350191116345016],
                [18.64616721868515, 54.350264590007555],
                [18.64429235458374, 54.35038496146865],
                [18.64380955696106, 54.34947825867151],
                [18.644195795059204, 54.34944699270101],
                [18.644474744796753, 54.3499847640796],
                [18.6468243598938, 54.34971587926996],
                [18.647403717041016, 54.349603322315645],
                [18.647607564926147, 54.34970337295693],
                [18.65280032157898, 54.348552775876065],
                [18.652961254119873, 54.348702855583035]
              ]
            ]
          }
        }
      }
```

![image](https://github.com/markulaw/geo-survey/assets/62136542/ae722072-dbb2-4374-a892-efdff9a478ca)

---

#### <span id="polygon"></span> Polygon type question
1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "Polygon")
3. <font color="purple">"question"</font> - question content (string)
4. (optional) <font color="purple">"mapUrlForQuestion"</font> - link to the map, which will be used only in this question (example of a free one: https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png)
5. (optional) <font color="purple">"mapCenter"</font> - the point on which the map is centered only in this question (coordinates [latitude (number), longitude (number)])
6. (optional) <font color="purple">"mapZoom"</font> - map zoom only in this question (number, scope: 0-18, 0 - min zoom, 18 - max zoom)
7. (optional) <font color="purple">"acceptableMin"</font> - the minimum percentage of hits on the polygon that will be scored (number)
8. <font color="purple">"type"</font> - GeoJSON type (string - "Polygon")
9. <font color="purple">"coordinates"</font> - coordinates of the good answer (coordinates (number) array - [ [longitude!, latitude!], [...] ] )
10. (optional) <font color="purple">"scoringCategories"</font> - as above
```json
      {
        "id": 3,
        "answerType": "Polygon",
        "question": "Select the area of the Main City district in Gdańsk.",
        "mapCenter": [52.114503, 19.423561],
        "mapZoom": 6.5,
        "answer": {
          "acceptableMin": 50,
          "geometry": {
            "type": "Polygon",
            "coordinates": [
              [
                [18.645601272583008, 54.35222957092619],
                [18.653197288513184, 54.35222957092619],
                [18.653197288513184, 54.358331824292414],
                [18.645601272583008, 54.358331824292414],
                [18.645601272583008, 54.35222957092619]
              ]
            ]
          }
        }
      }
```

![image](https://github.com/markulaw/geo-survey/assets/62136542/6b05a4ed-c3b9-4952-a956-3ed3d467e9cf)

---

#### <span id="singlechoice"></span> Single choice type question

1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "SingleChoice")
3. <font color="purple">"question"</font> - question content (string)
4. <font color="purple">"type"</font> - type (string - "SingleChoice")
5. <font color="purple">"answers"</font> - an array of available answer choices (string [])
6. <font color="purple">"points"</font> - scoring for selected answers, answer from first index -> points from first index (number [])
7. (optional) <font color="purple">"scoringCategories"</font> - as above

```json
      {
        "id": 4,
        "answerType": "SingleChoice",
        "question": "How would you rate your knowledge of Gdansk?",
        "answer": {
          "geometry": {
            "type": "SingleChoice"
          },
          "answers": ["High", "Medium", "Low"],
          "points": [1, 1, 0]
        }
      }
```

![image](https://github.com/markulaw/geo-survey/assets/62136542/b22f4a39-1ccb-490e-b520-09d54f7e3eea)

---

#### <span id="multiplechoices"></span> Multiple choices type question
1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "MultipleChoice")
3. <font color="purple">"question"</font> - question content (string)
4. <font color="purple">"type"</font> - type (string - "MultipleChoice")
5. <font color="purple">"answers"</font> - an array of available answer choices (string [])
6. <font color="purple">"points"</font> - scoring for selected answers, answer from first index -> points from first index (number [])
7. (optional) <font color="purple">"scoringCategories"</font> - as above
```json
      {
        "id": 5,
        "answerType": "MultipleChoice",
        "question": "Which of the following activities bring you joy in your local community? (Select all that apply)?",
        "answer": {
          "geometry": {
            "type": "MultipleChoice"
          },
          "answers": ["Attending community events", "Exploring nature trails", "Visiting local parks", "Interacting with local art installations", "Participating in community sports events"],
          "points": [1, 1, 1, 0, 0]
        }
      }
```

![image](https://github.com/markulaw/geo-survey/assets/62136542/843562a5-c29f-476f-988b-6852b7d33d7f)

---

#### <span id="singleimage"></span> Single image choice type question

(Images needed to the question place in 'Image management' under 'Add an image to the survey'. Once added, they will be in the path ''/api/images', in "answers" omit image extensions.) 

1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "SingleImage")
3. <font color="purple">"question"</font> - question content (string)
4. <font color="purple">"type"</font> - type (string - "SingleImage")
5. <font color="purple">"answers"</font> - an array of available image answer choices (string [] - paths to images)
6. <font color="purple">"points"</font> - scoring for selected answers, answer from first index -> points from first index (number [])
7. (optional) <font color="purple">"scoringCategories"</font> - as above
```json
      {
        "id": 6,
        "answerType": "SingleImage",
        "question": "Choose the place that seems safest to you.",
        "answer": {
          "geometry": {
            "type": "SingleImage"
          },
          "answers": [
            "/api/images/img1",
            "/api/images/img2",
            "/api/images/img3",
            "/api/images/img4"
          ],
          "points": [1, 1, 1, 0]
        }
      }
```
![image](https://github.com/markulaw/geo-survey/assets/62136542/cf025b05-b1d3-4d05-8232-a6ff77e432bb)

---

#### <span id="multipleimages"></span> Multiple images choice type question

(Images needed to the question place in 'Image management' under 'Add an image to the survey'. Once added, they will be in the path ''/api/images', in "answers" omit image extensions.) 

1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "Images")
3. <font color="purple">"question"</font> - question content (string)
4. (optional - <font color="red">can be to added in all types of questions</font>) <font color="purple">"img"</font> - image under the question (string - a path to an image)
5. <font color="purple">"type"</font> - type (string - "Images")
6. <font color="purple">"answers"</font> - an array of available image answer choices (string [] - paths to images without their extensions)
7. <font color="purple">"points"</font> - scoring for selected answers, answer from first index -> points from first index (number [])
8. (optional) <font color="purple">"scoringCategories"</font> - as above
```json
      {
        "id": 7,
        "answerType": "Images",
        "question": "Point out maps that are readable to you.",
        "img": "/api/images/img0",
        "answer": {
          "geometry": {
            "type": "Images"
          },
          "answers": [
            "/api/images/img1",
            "/api/images/img2",
            "/api/images/img3",
            "/api/images/img4",
            "/api/images/img5",
            "/api/images/img6"
          ],
          "points": [-0.25, 0.25, 0.25, -0.25, 0.25, 0.25]
        }
      }
```

![image](https://github.com/markulaw/geo-survey/assets/61965733/f9699f04-ffbe-4763-bf8e-91a660e788f2)

---

#### <span id="slider"></span> Slider type question
1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "Slider")
3. <font color="purple">"question"</font> - question content (string)
4. <font color="purple">"type"</font> - type (string - "Slider")
5. <font color="purple">"minSlider"</font> - the lowest value of the slider (number)
6. <font color="purple">"maxSlider"</font> - the highest value of the slider (number)
7. <font color="purple">"goodAnswer"</font> - a correct answer that will be scored
8. (optional) <font color="purple">"scoringCategories"</font> - as above
```json
      {
        "id": 8,
        "answerType": "Slider",
        "question": "What is your percentage of satisfaction with the peacefulness of your neighborhood?",
        "answer": {
          "geometry": {
            "type": "Slider"
          },
          "minSlider": 0,
          "maxSlider": 100,
          "goodAnswer": 50
        }
      }
```

![image](https://github.com/markulaw/geo-survey/assets/62136542/20ec862e-8ff2-42a4-898d-b464216bf0ef)

---

#### <span id="table"></span> Table type question
1. <font color="purple">"id"</font> - survey number (number)
2. <font color="purple">"answerType"</font> - answer type (string - "Table")
3. <font color="purple">"question"</font> - question content (string)
4. <font color="purple">"type"</font> - type (string - "Table")
5. <font color="purple">"table"</font> - question rows (string [])
6. <font color="purple">"answers"</font> - an array of available image answer choices (string [] - paths to images)
7. <font color="purple">"points"</font> - scoring for selected answers (number [])
7. (optional) <font color="purple">"scoringCategories"</font> - as above
```json
      {
        "id": 9,
        "answerType": "Table",
        "question": "Have you visited Gdansk via:",
        "answer": {
          "geometry": {
            "type": "Table"
          },
          "table": [
            "Airplane",
            "Train",
            "Bus",
            "Car"
          ],
          "answers": [
            "Never",
            "Once",
            "Several times"
          ],
          "points": [
            0,
            0.5,
            1,
            0,
            0.5,
            1,
            0,
            0.5,
            1,
            0,
            1,
            1
          ]
        }
      }
```
![image](https://github.com/markulaw/geo-survey/assets/62136542/13351ecf-7d35-4c2e-8e9d-4ba9573d0c16)

