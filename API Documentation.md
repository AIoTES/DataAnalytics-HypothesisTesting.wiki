# Hypothesis Testing API

The Hypothesis Testing API is responsible for providing an access point to other components for performing statistical inference on their data, for example Anova and TTest.

There are two hypothesis testing service availble;

**1. Anova** <br />
**2. T Test**

The following table summarizes the web information needed to access the supported services of the Hypothesis Testing API:


**Table 1:** Hypothesis Testing API Description

| Attribute | Value |
| -------- | -------- |
| Method     | POST     |
| Base URL     | /hypothesisTesting     |
| Headers     | Content-Type: application/json     |
| Sub-services     | /anova 	<br /> /ttestonesample <br /> /ttestonesamplehypothesis <br /> /ttesttwosample <br /> /ttesttwosamplehypothesis     |



<div align="center"> 

**Table 1:** Hypothesis Testing API Description <br />

| Attribute | Value |
| -------- | -------- |
| Method     | POST     |
| Base URL     | /hypothesisTesting     |
| Headers      | Content-Type: application/json     |
| Sub-services |  /anova 	<br /> /ttestonesample <br /> /ttestonesamplehypothesis <br /> /ttesttwosample <br /> /ttesttwosamplehypothesis|
</div>

Each supported sub-service is described in detail below;

## 1. Anova `(/anova)`

The Anova service is responsible for performing a One-way Anova Test. This test takes dependent and independent variable as input and performs Anova test on both variables. Below are the detailed description of the input and output of Anova API.

The following table represents the JSON schema of the input data that the Anova service needs to perform the test. It takes the dependent and independent variable names in the `options` property and samples data in the `dataDesc` property.

<div align="center"> 

**Table 2:** JSON Schema of Anova API Input
</div>

```json 
{
  "type": "object",
  "properties": {
    "dataDesc": {"$ref": "#/definitions/dataDesc"},
    "options": {
      "type": "object",
      "properties": {
        "dependentVariable": {
          "type": "string",
          "description": "A name of variable whose values depends on previous measured values"
        },
        "independentVariable": {
          "type": "string",
          "description": "A name of independent variable."
        }
      }
    }
  }
}
 ```

The following table represents an example scenario of Anova test, where `stress` (stress level) is a dependent variable and `time` (time on which stress level is measured) is an independent variable. The independent variable `time` has three levels, i.e. `normal`, `announces layoffs` and `during layoffs`.

<div align="center"> 

**Table 3:** Example of Anova API Input
</div>

```json 
{
  "dataDesc": {
    "data": {
      "normal": [2,3,7,2,6],
      "announced layoffs": [10,8,7,5,10],
      "during layoffs": [10,13,14,13,15]
    }
  },
  "options": {
    "depenedentVariable": "stress",
    "indepenedentVariable": "time"
  }
}
 ```

The following table represents the JSON schema of the outputs which will be returned by Anova service. The Anova service will return two values, i.e. `fstatistics` and `pvalue`. 

<div align="center"> 

**Table 4:** JSON Schema of Example of Anova API Output
</div>

```json 
{
  "type": "object",
  "properties": {
    "fStatistic": {
      "type": "number",
      "description": "The f statistics calculated by the Anova algorithm."
    },
    "pvalue": {
      "type": "number",
      "description": "The final value (p-value) that will determine whether the 
                      proposed hypothesis correspond to the null 
                      hypothesis or not."
    }
  }
}
 ```

The following table represents an example output returned by the Anova service.

<div align="center"> 

**Table 5:** Example of Anova API Output
</div>

```json 
{
  "fStatistic": 0,
  "pValue": 0
}
 ```


## 2. T Test

The T Test service are responsible for performing different types of T Test and their hypothesis testing, i.e. One Sample T Test and Two Sample T Test (both paired and unpaired). The T Test service has four APIs as listed below.

### 2.1 One Sample T Test `(/ttestonesample)`

This API service performs a one sample T Test on the sample data provided as input. There are two properties which need to be provided as input to this service, i.e. `compareToMean` and `sample1` (Sample Data). The following table describes the JSON schema of the input which can be processed by the One Sample T Test service.

<div align="center"> 

**Table 6:**  JSON Schema of One Sample T Test API Input
</div>

```json 
{
  "type": "object",
  "properties": {
    "dataDesc": {
      "type": "object",
      "properties": {
        "compareToMean": {
          "type": "double",
          "description": ""
        },
        "sample1": {
          "type": "array",
          "description": "The array of values of the sample on which the one sample t test will be performed.",
          "items": {
            "type": "double"
          }
        }
      }
    }
  }
}
 ```

The following table represents an example input data on which T Test will be performed, where we have sample data `(sample1)` and `compareToMean` value.

<div align="center"> 

**Table 7:**  Example of One Sample T Test API Input
</div>

```json 
{
  "dataDesc": {
    "compareToMean": 2.5,
    "sample1": [ 1.0, 2.0 ,3.0 ]
  }
}
 ```

The following table represents the JSON schema of the output to be returned by the One Sample T Test service. It returns two values calculated by this service, i.e. `tStatistic` and `pvalue`.

<div align="center"> 

**Table 8:**  JSON Schema of One Sample T Test API Output
</div>

```json 
{
  "type": "object",
  "properties": {
    "tStatistic": {
      "type": "number",
      "description": "The t statistics calculated by the T Test algorithm."
    },
    "pvalue": {
      "type": "number",
      "description": "The final value (p-value) that will determine whether the 
                      proposed hypothesis correspond to the null 
                      hypothesis or not."
    }
  }
}
 ```

The following table represents an example output returned by the One Sample T Test service.

<div align="center"> 

**Table 9:**  Example of One Sample T Test API Output
</div>

```json 
{
  "pValue": 0.4777670321329065,
  "tStatistic": -0.8660254037844387
}
 ```

### 2.2 One Sample T Test Hypothesis Testing `(/ttestonesamplehypothesis)`

This API call is performed to test a T Test Hypothesis based on the provided `alpha` value and sample data `(sample1)`. The following table represents the JSON schema of the input data to be provided to the One Sample T Test Hypothesis Testing service. The input data is same as the One Sample T Test service, except the `alpha` value.

<div align="center">

**Table 10:**  JSON Schema of One Sample T Test Hypothesis Testing API Input
</div>

```json 
{
  "type": "object",
  "properties": {
    "dataDesc": {
      "type": "object",
      "properties": {
        "compareToMean": {
          "type": "double",
          "description": ""
        },
        "sample1": {
          "type": "array",
          "description": "The array of values of the sample on which the one sample t test will be performed.",
          "items": {
            "type": "double"
          }
        }
      }
    },
    "options": {
      "type": "object",
      "properties": {
        "alpha": {
          "type": "double",
          "description": "The alpha value used in the rejection or acceptance of hypothesis testing."
        }
      }
    }
  }
}
 ```

The following table describes an example input data to the One Sample T Test Hypothesis Testing service.

<div align="center">

**Table 11:**  Example of One Sample T Test Hypothesis Testing API Input
</div>

```json 
{
  "dataDesc": {
    "compareToMean": 2.5,
    "sample1": [ 1.0, 2.0, 3.0 ]
  },
  "options": {
    "alpha": 0.04
  }
}
 ```

The following table represents the JSON schema of the output which will be returned by the One Sample T Test Hypothesis Testing service. I will return only one property, i.e. `rejectNullHypothesis` which will either be `true` or `false`. True means null hypothesis rejected and false otherwise.

<div align="center"> 

**Table 12:**  JSON Schema of One Sample T Test Hypothesis Testing API Output
</div>

```json 
{
  "type": "object",
  "properties": {
    "rejectNullHypothesis": {
      "type": "boolean",
      "description": "This value will either be true or false. True means null hypothesis rejected and false otherwise."
    }
  }
}
 ```

The following table represents an example output returned by the One Sample T Test Hypothesis Testing service. Here the value returned for `rejectNullHypothesis` is `false`, which means the null hypothesis is not rejected.

<div align="center"> 

**Table 13:**  Example of One Sample T Test Hypothesis Testing API Output
</div>

```json 
{
  "rejectNullHypothesis": false
}
 ```

### 2.3 Two Sample T Test `(/ttesttwosample)`

The Two Sample T Test API service is responsible for performing a Two Sample T Test. You can specify the T Test Type in the `tTestType` property, either as `paired` or `unpaired`. This service takes two samples as input data in the `sample1` and `sample2` properties. The following table represents the JSON schema of the input data which can be processed by this service.

<div align="center"> 

**Table 14:**  JSON Schema of Two Sample T Test API Input
</div>

```json 
{
  "type": "object",
  "properties": {
    "dataDesc": {
      "type": "object",
      "properties": {
        "sample1": {
          "type": "array",
          "description": "The array of values of the sample 1 on which the one sample t test will be performed.",
          "items": {
            "type": "double"
          }
        },
        "sample2": {
          "type": "array",
          "description": "The array of values of the sample 2 on which the one sample t test will be performed.",
          "items": {
            "type": "double"
          }
        }
      }
    },
    "options": {
      "type": "object",
      "properties": {
        "tTestType": {
          "type": "string",
          "description": "This value determines which type of t test will be performed, either paired or unpaired. It can take only two values, i.e. paired or unpaired."
        }
      }
    }
  }
}
 ```

The following table represents an example input data which can be processed by the Two Sample T Test service. It will perform a Paired Two Sample T Test, as specified in `tTestType`, on the sample data provided in `sample1` and `sample2`.

<div align="center"> 

**Table 15:**  Example of Two Sample T Test API Input
</div>

```json 
{
  "dataDesc": {
    "sample1": [ 101, 124, 89, 57, 135, 98, 69, 105, 114, 106, 97, 121, 93, 116, 102, 71, 88, 108, 144, 99 ],
    "sample2": [ 113, 127, 89, 70, 127, 104, 69, 127, 115, 99, 104, 120, 95, 129, 106, 71, 94, 112, 154, 96 ]
  },
  "options": {
    "tTestType": "paired"
  }
}
 ```

The Two Sample T Test API will return two values, i.e. `t-statistics` and `p-value` calculated by the Two Sample T Test. The following table represents the JSON schema of the output which will be returned by the Two Sample T Test service.

<div align="center"> 

**Table 16:**  JSON Schema of Two Sample T Test API Output
</div>

```json 
{
  "type": "object",
  "properties": {
    "tStatistic": {
      "type": "number",
      "description": "The t statistics calculated by the T Test algorithm."
    },
    "pvalue": {
      "type": "number",
      "description": "The final value (p-value) that will determine whether the 
                      proposed hypothesis correspond to the null 
                      hypothesis or not."
    }
  }
}
 ```

The following table represents an example output returned by the Two Sample T Test service.

<div align="center">

**Table 17:**  Example of Two Sample T Test API Output
</div>

```json 
{
  "pValue": 0.01815972433939248,
  "tStatistic": -2.5849213105659876
}
 ```

### 2.4 Two Sample T Test Hypothesis Testing `(/ttesttwosamplehypothesis)`

The Two Sample T Test Hypothesis Testing API is performed to test a Two Sample T Test Hypothesis based on `alpha` value provided. The input data is same as Two Sample T Test, except the `alpha` value. The following table represents the JSON schema of the input which be processed by this service.

<div align="center">

**Table 18:**  JSON Schema of Two Sample T Test Hypothesis Testing API Input
</div>

```json 
{
  "type": "object",
  "properties": {
    "dataDesc": {
      "type": "object",
      "properties": {
        "sample1": {
          "type": "array",
          "description": "The array of values of the sample 1 on which the one sample t test will be performed.",
          "items": {
            "type": "double"
          }
        },
        "sample2": {
          "type": "array",
          "description": "The array of values of the sample 2 on which the one sample t test will be performed.",
          "items": {
            "type": "double"
          }
        }
      }
    },
    "options": {
      "type": "object",
      "properties": {
        "alpha": {
          "type": "double",
          "description": "The alpha value used in the rejection or acceptance of hypothesis testing."
        },
        "tTestType": {
          "type": "string",
          "description": "This value determines which type of t test will be performed, either paired or unpaired. It can take only two values, i.e. paired or unpaired."
        }
      }
    }
  }
}
 ```

The following table represents an example input to the Two Sample T Test Hypothesis Testing service.

<div align="center">

**Table 19:**  Example of Two Sample T Test Hypothesis Testing API Input
</div>

```json 
{
  "dataDesc": {
    "sample1": [ 101, 124, 89, 57, 135, 98, 69, 105, 114, 106, 97, 121, 93, 116, 102, 71, 88, 108, 144, 99 ],
    "sample2": [ 113, 127, 89, 70, 127, 104, 69, 127, 115, 99, 104, 120, 95, 129, 106, 71, 94, 112, 154, 96 ]
  },
  "options": {
    "alpha": 0.05,
    "tTestType": "paired"
  }
}
 ```

The Two Sample T Test Hypothesis Testing API service returns a single property, i.e. `rejectNullHypothesis` which can either be `true` or `false`. True means null hypothesis rejected and false otherwise. The following represents the JSON schema of the output returned by this service. 

<div align="center"> 

**Table 20:**  JSON Schema of Two Sample T Test Hypothesis Testing API Output
</div>

```json 
{
  "type": "object",
  "properties": {
    "rejectNullHypothesis": {
      "type": "boolean",
      "description": "This value will either be true or false. True means null hypothesis rejected and false otherwise."
    }
  }
}
 ```

The following table represents an example output returned by the Two Sample T Test Hypothesis Testing service. Here the value returned for `rejectNullHypothesis` is `true`, which means the null hypothesis is rejected.

<div align="center">

**Table 21:**  Example of Two Sample T Test Hypothesis Testing API Output
</div>

```json 
{
  "rejectNullHypothesis": true
}
 ```