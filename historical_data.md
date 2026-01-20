# Custom load 

The application now supports custom load of different files from the past in order to extract necessary data for reviewing values and create various dashboards.

## Useful links

Postman: https://www.postman.com/downloads/

## Steps to do

In order to obtain the data, the following steps should be done:

### Step 1 - Extract the files

Choose a period for extracting the files processed in that period.

After that, make an API call at the following endpoint:

</br>
POST <b>https​&#65279;://&lt;backend-url&gt;/influxdb/load-historical-data</b>

</br>
with the following body:

```
{
    "bridge_name": "<bridge_name>", // Name of the bridge
    "start_date": "<start_date>", // The format of the date should be: YYYY-MM-DD HH:MM:ss
    "end_date": "<end_date>", // The format of the date should be: YYYY-MM-DD HH:MM:ss
}
```

Or if you want to process some specific channels only of the measured sensors, add the **specific_channels** parameter, like in the following example:

```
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

```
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
POST <b>http​s&#65279;://&lt;backend-url&gt;/influxdb/load-historical-data-processing-status</b>

</br>
with the following body:

```
{
    "bucket_name": "<bucket_name>", // Name of the bucket generated at the Step 1
    "bridge_name": "<bridge_name>" // Name of the bridge
}
```

</br>
The response contains the status of the processed files:

```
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
Second call: Returns the <i>PROCESSING IN PROGRESS</i> status
</br>

<img width="1443" height="900" alt="image" src="https://github.com/user-attachments/assets/fa1dfdb1-973c-4815-8e98-ec7e6a87002a" />

</br>
</br>
Last call: Returns status about completed files. When everything is fine and the status displayed is <i>ALL FILES PROCESSED SUCCESSFULLY</i>, then the data is ready to be checked in Grafana
</br>

<img width="1446" height="849" alt="image" src="https://github.com/user-attachments/assets/a1d639d4-bf6c-4447-a4b5-d7ff4177f084" />

</br>

### Step 3 - Check data in Grafana

Go to **Grafana** and create a dashboard with the query that is needed to be analyzed. Make sure to use the bucket name retrieved from the **Step 1**.

<img width="1915" height="908" alt="image" src="https://github.com/user-attachments/assets/44f1c2af-df9e-4385-9a00-803b889aee17" />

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
</br>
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

</br>
GET <b>https​&#65279;://&lt;backend-url&gt;/influxdb/get-all-historical-data-buckets-information</b>


The response contains all the information in the <b>data</b> field:

```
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

</br>
POST <b>https​&#65279;://&lt;backend-url&gt;/influxdb/unload-historical-data</b>

with the following body:

```
{
    "bucket_name": "<bucket_name>", // Name of the bucket generated at the Step 1
    "bridge_name": "<bridge_name>" // Name of the bridge
}
```

The response contains the status of the operation:

```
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
