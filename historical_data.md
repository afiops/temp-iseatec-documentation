# Historical data load 

The application now supports historical load of different files in order to extract necessary data for reviewing values and create various dashboards.

## Prerequisites

### Step 1 - Download Postman

Download link for Postman: https://www.postman.com/downloads/

### Step 2 - Installation

Open the downloaded installer. Choose the **Continue without an account** option:

<img width="1593" height="996" alt="postman_installation_1" src="https://github.com/user-attachments/assets/af298933-be2a-4a8c-b273-6e1793b0b4f4" />
</br>
</br>
</br>
</br>

After that, choose the **Open Lightweight API Client** option:

<img width="1596" height="996" alt="postman_installation_2" src="https://github.com/user-attachments/assets/f826196b-f953-4051-a142-c642bc37c9b2" />
</br>
</br>
</br>
</br>

If everything is done, this is the screen that it should appear:

<img width="1618" height="1004" alt="postman_installation_3" src="https://github.com/user-attachments/assets/bdc5bc43-b0ad-4e23-aca0-42fd4f52f474" />
</br>
</br>
</br>
</br>

## Load historical data - Steps to do

In order to obtain the data, the following steps from below should be followed.

### Backend URLs:

On every call that is presented below, instead of **<backend-url>** placeholder, use the backend API URL according to desired organization:

- ARGETEC: **backend-api.arge.afiops.com**
- ISEATEC: **backend-api.iseatec.afiops.com**
- REVOTEC: **backend-api.revotec.afiops.com**

### Using POSTMAN

From each endpoint call, the URL presented in each step with the according type should be entered. For example, if the first step is done, the presented URL is inserted in the textbox where the _Enter URL or paste text_ is written:

<img width="1618" height="1004" alt="postman_usage_1" src="https://github.com/user-attachments/assets/09b90e45-a5d0-4ef8-8bc1-75c793448694" />
</br>
</br>
</br>
</br>

After the URL is inserted, the type of the request that is going to be sent should be chosen. For example, from the first step, **POST** is the request type and the it should be changed accordingly from the box at the left of the URL textbox:

<img width="1618" height="1008" alt="postman_usage_2" src="https://github.com/user-attachments/assets/0f160fd8-cc57-47a3-bbfe-38500c44e01c" />
</br>
</br>
</br>
</br>

The final result should look like this:

<img width="1618" height="1008" alt="postman_usage_3" src="https://github.com/user-attachments/assets/2c3afc7d-211a-4211-aa5e-28429c3ab61f" />
</br>
</br>
</br>
</br>

**Note:** Some calls will require aditional data. For example, the _POST_ calls will need a **BODY** as described in the steps from below. To insert a body, the **Body** option should be chosen from below the URL textbox:

<img width="1618" height="1008" alt="postman_usage_4" src="https://github.com/user-attachments/assets/dfaf6b73-3e2d-48bf-a618-bbaa9a3ff54f" />
</br>
</br>
</br>
</br>

Most of the calls will also need the **body type**. After the _Body_ options was chosen, the window from below the URL textbox is changed. In order to change the body type, the **raw** option should be chosen:

![postman_usage_5](https://github.com/user-attachments/assets/568268df-acb2-4fc6-b9d9-6c86deb0b4f0)
</br>
</br>
</br>
</br>

When changed to _raw_ type, a new option will appear in this window that is needed to be changed accordingly to the request. For example, for _Step 1_ from below, the body should be **JSON** type. The option from the right should be selected and from the opened dropdown, the _JSON_ type should be selected:

<img width="1618" height="1008" alt="postman_usage_6" src="https://github.com/user-attachments/assets/e8e065c0-a0d9-41d7-ba58-8272ff407bb6" />
</br>
</br>
</br>
</br>

In the next step, the body can be inserted for the desired request. For example, for the first step from below, the code snippet which shows the body template can be copied to clipboard and pasted it into Postman in the body area:

<img width="1618" height="1008" alt="postman_usage_7" src="https://github.com/user-attachments/assets/57d1daff-24ff-45b6-af9e-fa54b79e939a" />
</br>
</br>
</br>
</br>

Before sending the request, the placeholders between the quotes should be replaced with the data needed: 

<img width="1618" height="1008" alt="postman_usage_8" src="https://github.com/user-attachments/assets/0c9bdcb6-0b6d-43aa-a1c3-34193365d592" />
</br>
</br>
</br>
</br>

Finally, the request can be sent by pressing the **Send** button near the URL textbox:

<img width="1618" height="1008" alt="postman_usage_9" src="https://github.com/user-attachments/assets/2fbe5488-4b5a-4515-9328-5b9041a9abd9" />
</br>
</br>
</br>
</br>

After the request is sent, a response will be received. **Check** the respone section that is located under the body one:

<img width="1618" height="1008" alt="postman_usage_10" src="https://github.com/user-attachments/assets/ca096f72-a99f-4e39-9c89-2e6d5ad29aac" />
</br>
</br>
</br>
</br>

**Note:** If a request is successfully, a status code of **200 OK** should appear in the response area. **Check the response code** and report if anything goes wrong with the request along with some screenshots of the Postman operation.

<img width="1618" height="1008" alt="postman_usage_11" src="https://github.com/user-attachments/assets/88643089-fd0f-44ba-94d6-82dd52a8f243" />
</br>
</br>
</br>
</br>

Example image if something wrong happens and how a screenshot should look:

<img width="1618" height="1008" alt="postman_usage_12" src="https://github.com/user-attachments/assets/76339247-a32b-4c72-883d-5ac6432134ec" />
</br>
</br>
</br>
</br>

### Step 1 - Extract the files

Choose a period for extracting the files processed in that period.

After that, make an API call at the following endpoint:

$${\color{orange}POST}$$ https://\<backend-url\>/influxdb/load-historical-data
</br>
</br>

with the following body of **JSON** type:

```json
{
    "bridge_name": "<bridge_name>", // Name of the bridge
    "start_date": "<start_date>", // The format of the date should be: YYYY-MM-DD HH:MM:ss
    "end_date": "<end_date>" // The format of the date should be: YYYY-MM-DD HH:MM:ss
}
```

Or if you want to process some specific channels only of the measured sensors, add the **specific_channels** parameter, like in the following example:

```json
{
    "bridge_name": "<bridge_name>", // Name of the bridge
    "start_date": "<start_date>", // The format of the date should be: YYYY-MM-DD HH:MM:ss
    "end_date": "<end_date>", // The format of the date should be: YYYY-MM-DD HH:MM:ss
    "specific_channels": ["channel_name_1", "channel_name_2", "channel_name_3"] // This parameter is optional. Example ["ACC_A10_121x", "ACC_A10_121y","ACC_A10_121z"]
}
```

</br>
In order to do this, use Postman application for making these call:

<img width="1444" height="848" alt="image" src="https://github.com/user-attachments/assets/cb673441-3cd9-4063-8af4-1aa42eeaa0b0" />


</br>
As you can see, the response contains the status of the call and the name of the temporary bucket that was created:

```json
{
    "status": 200, // 200 - means everything is OK
    "bucket_name": "<created_bucket_name>"
}
```

**Note** If the selected period does not contain any valid data or the bucket name doesn't exist, the endpoint will respond accordingly:

Invalid bridge name:

<img width="1440" height="849" alt="image" src="https://github.com/user-attachments/assets/0d5a62ce-8e91-4a76-b585-5cd0a63831c0" />


Invalid selected period:

<img width="1444" height="845" alt="image" src="https://github.com/user-attachments/assets/ebe9f4e6-6cbc-4937-9c2b-c4f8f6152241" />



Use the returned bucket name to check the data in **Grafana** (Go to provided Grafana URL)

</br>

### Step 2 - Check progress of processing selected files

Until checking the data in Grafana, the files need to be reprocessed. The status of this operation can be checked using the following endpoint:

</br>
$${\color{orange}POST}$$ https://\<backend-url\>/influxdb/load-historical-data-processing-status
</br>

with the following body of **JSON** type:

```json
{
    "bucket_name": "<bucket_name>", // Name of the bucket generated at the Step 1
    "bridge_name": "<bridge_name>" // Name of the bridge
}
```

</br>
The response contains the status of the processed files:

```json
{
    "status": 200, // 200 - means everything is OK
    "result": {
        "custom_load_status": {
            "total_files": 3, // Total number of files extracted from the selected period
            "total_files_processed_failed": 0, // Total number of failed processed files
            "total_files_processed_success": 3, // Total number of successfully processed files
            "total_files_remained_for_process": 0, // Total number of remaining files to process
            "total_files_in_progress": 0 // Total number of files that are in progress
        },
        "bridge_name": "<bridge_name>>", // Name of the bridge that is queried for
        "bucket_name": "<bucket_name>", // Name of the bucket that holds the processed information from the extracted files
        "status": <status_value> // Status type based on extracted files - Possible values: PENDING PROCESSING, PROCESSING IN PROGRESS, ALL FILES PROCESSED SUCCESSFULLY, PARTIAL SUCCESS, ALL FILES FAILED
    }
}
```

</br>
This endpoint supports as many calls that are needed to be made in order to check the progress of processing. For example:

</br>
</br>
First call: Returns the <i>PENDING PROCESSING</i> status
</br>

<img width="1440" height="847" alt="image" src="https://github.com/user-attachments/assets/10aa5773-6018-44b1-84a3-16aa10a8c5d5" />
</br>
</br>
</br>
</br>

Second call: Returns the _PROCESSING IN PROGRESS_ status
</br>

<img width="1443" height="900" alt="image" src="https://github.com/user-attachments/assets/fa1dfdb1-973c-4815-8e98-ec7e6a87002a" />
</br>
</br>
</br>
</br>

Last call: Returns status about completed files. When everything is fine and the status displayed is _ALL FILES PROCESSED SUCCESSFULLY_, then the data is ready to be checked in Grafana
</br>

<img width="1446" height="849" alt="image" src="https://github.com/user-attachments/assets/a1d639d4-bf6c-4447-a4b5-d7ff4177f084" />
</br>
</br>
</br>
</br>

### Step 3 - Check data in Grafana

Go to **Grafana** and create a dashboard with the query that is needed to be analyzed. Make sure to use the bucket name retrieved from the **Step 1**.

<img width="1915" height="908" alt="image" src="https://github.com/user-attachments/assets/44f1c2af-df9e-4385-9a00-803b889aee17" />
</br>
</br>
</br>
</br>

Examples of generated queries to see data in Grafana when creating a Dashboard:

All the channels:
</br>

```
from(bucket: "<bucket_name>")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_measurement"] == "<bucket_name>")
  |> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)
  |> yield(name: "mean")
```

Specific channels:
</br>

```
from(bucket: "<bucket_name>")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_measurement"] == "<bucket_name>")
  |> filter(fn: (r) => r["_field"] == "<channel_1>" or r["_field"] == "<channel_2>" or r["_field"] == "<channel_3>")
  |> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)
  |> yield(name: "mean")
```

### Step 4 - Retrieve all the historical data information

In order to keep track of all the historical data that was created and loaded, the following endpoint can extract and show all the information that is stored regarding the bridges and their used buckets:

**Important note:** This call is of **GET** type, so **no body is required**.

$${\color{green}GET}$$ https://\<backend-url\>/influxdb/get-all-historical-data-buckets-information


The response contains all the information in the **data**> field:

```json
{
    "status": 200,
    "message": "",
    "data": [
        {
            "bridge_name": "<bridge_name>", // Name of the bridge
            "bucket_data": [
                {
                    "bucket_name": "<bucket_name>", // Name of the bucket
                    "total_files": <number>, // Total files extracted in this bucket
                    "specific_channels": ["<ch_1>", "<ch_2>", ...], // An array of specific channels values that are extracted, "ALL" no specific channels were provided in Step 1
                    "start_date": "<timestamp>", // Timestamp of the first file in the selected period that is closest to the start_date period chosen at Step 1
                    "end_date": "<timestamp>" // Timestamp of the last file in the selected period that is closest to the end_date period chosen at Step 1
                },
                ...
            ]
        }
    ]
}
```

</br>
Example:

<img width="1444" height="850" alt="image" src="https://github.com/user-attachments/assets/1cf01a28-00ff-4bb8-aacf-18a3ec48ccdf" />
<img width="1442" height="843" alt="image" src="https://github.com/user-attachments/assets/6d154360-e396-40c0-a6db-ac91fba61f2b" />


</br>

### Step 5 - Cleanup the data

After the extracted data is no longer needed, it can be unloaded using the following endpoint:

$${\color{orange}POST}$$ https://\<backend-url\>/influxdb/unload-historical-data

with the following body of **JSON** type:

```json
{
    "bucket_name": "<bucket_name>", // Name of the bucket generated at the Step 1
    "bridge_name": "<bridge_name>" // Name of the bridge
}
```

The response contains the status of the operation:

```json
{
    "status": 200 // 200 - means everything is OK
}
```

If the *bucket_name* is invalid, or is a mandatory bucket like *fullData*, the application will respond accordingly.

**Notes**: The bucket name is **case sensitive**. Also, the bucket and bridge names can be used with the information retrieved from **Step 4**.

</br>
Example 1 - Bucket name is a temporary one and it was used in the previous steps:

<img width="1443" height="853" alt="image" src="https://github.com/user-attachments/assets/6ee84df8-d050-46a2-9a34-52d313fa4179" />

</br>
Example 2 - Bucket name is a mandatory one:

<img width="1445" height="846" alt="image" src="https://github.com/user-attachments/assets/2ccadaec-dd2f-4f1c-8b8d-8c48b390c0db" />

</br>
Example 3 - Bucket name does not exists:

<img width="1444" height="848" alt="image" src="https://github.com/user-attachments/assets/fdbc960d-809c-40a0-80e1-fb24d9b5051a" />

</br>

After deletion, the data in Grafana cannot be retrieved anymore:

<img width="1914" height="913" alt="image" src="https://github.com/user-attachments/assets/3f9a4534-9884-461f-bb58-4dab26a9ada3" />
