# REST API v2
To call the functions of FOSSLight, you can use the REST API.
<br><br>


## How to start  
{: .left-bar-title }  
To call the REST API, **Token** mush be issued in advance.  
**Token** can only be issued in [User Settings](https://fosslight.org/hub-guide-en/tips/5_etc/1_user_settings.html).
<br><br><br>

## REST API List  
{: .left-bar-title } 
Refer to the link below for API operation and return value.  
- For FOSSLight Hub(LGE Only) : <a href="https://osc.lge.com/swagger-ui/index.html?urls.primaryName=v2" target="_blank">https://osc.lge.com/swagger-ui/index.html?urls.primaryName=v2</a> (integration server : <a href="http://osc.lge.com" target="_blank">http://osc.lge.com</a>) <br>
- For FOSSLight Hub Dev(LGE Only) : <a href="http://osc-dev.lge.com/swagger-ui/index.html?urls.primaryName=v2" target="_blank">http://osc-dev.lge.com/swagger-ui/index.html?urls.primaryName=v2</a> (integration server : <a href="http://osc-dev.lge.com" target="_blank">http://osc-dev.lge.com</a>)<br>  
- For Enterprise : <a href="https://enterprise.fosslight.org/swagger-ui/index.html?urls.primaryName=v2" target="_blank">https://enterprise.fosslight.org/swagger-ui/index.html?urls.primaryName=v2</a> (integration server : <a href="http://enterprise.fosslight.org" target="_blank">http://enterprise.fosslight.org</a>)<br> 
   
### 0. Header  
{: .specific-title }    
This is a feature provided to make authentication easier when using Swagger UI. If you are conducting tests with Curl or other API testing tools, you need to include the token information in the header for each API.<br>  

<table>
    <tr>
        <th style="font-weight: bold; padding: 10px;">Key</th>
        <th style="font-weight: bold; padding: 10px;">Required</th>
        <th style="font-weight: bold; padding: 10px;">Type</th>
        <th style="font-weight: bold; padding: 10px;">Value</th>
    </tr>
    <tr>
        <td style="padding: 10px;">Authorization</td>
        <td style="padding: 10px; text-align: center;">O</td>
        <td style="padding: 10px;">String</td>
        <td style="padding: 10px;">Issued token information</td>
    </tr>
</table>  

- **How to Enter Token When Using Swagger UI**  
    - Click the Authorize button.  
    ![OpenAPI](images/rest_api_authorize.png){: style="width:500px; height:150px;" .styled-image}  
    -  After entering the token information in the Value field of the popup, click the Authorize button.  
    ![Authorize](images/rest_api_authorize_detail.png){:  style="width:500px; height:250px;" .styled-image}   




### 1. Check OSS & License information  
{: .specific-title }   

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/license</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query the license information.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">licenseName</strong>: The name of the license to be queried</li>
                    <li><strong class="highlight-black">licenseNameExact</strong>: If set to true, only licenses that exactly match the value entered in licenseName will be listed(default = Y)</li>
                    <li><strong class="highlight-black">countPerPage</strong>: The number of items to be listed at once (default = 10000)</li>
                    <li><strong class="highlight-black">page</strong>: The page number to query (default = 1)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/oss</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query Open Source information.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">cveId</strong>: Value of the cve Id to query</li>
                    <li><strong class="highlight-black">downloadLocation</strong>: Value of the download location to query</li>
                    <li><strong class="highlight-black">downloadLocationExact</strong>: If set to true, only open source that exactly matches the value entered in downloadLocation will be listed (default = Y)</li>
                    <li><strong class="highlight-black">ossName</strong>: Name of the open source to query</li>
                    <li><strong class="highlight-black">ossNameExact</strong>: If set to true, only open source that exactly matches the value entered in ossName will be queried (default = Y)</li>
                    <li><strong class="highlight-black">ossVersion</strong>: Version of the open source to query</li>
                    <li><strong class="highlight-black">countPerPage</strong>: Number of items to be listed at once (default = 10000)</li>
                    <li><strong class="highlight-black">page</strong>: Page number to query (default = 1)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;"> 
            <td><span class="highlight">POST /api/v2/oss</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                <span style="color: red;">(Admin only)</span> Register Open Source.<br><br>
                <ul class="description-list">
                    <li>Input data according to the ossMaster format</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/refine-download-location</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                <span style="color: red;">(Admin only)</span> Refine OSS information.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">UPDATE DOWNLOAD LOCATION FORMAT</strong>: Update the Download location to match the format supported by Pre-review > Open Source.</li>
                    <li><strong class="highlight-black">REMOVE DUPLICATED DOWNLOAD LOCATION</strong>: Remove duplicate download locations.</li>
                    <li><strong class="highlight-black">PUT PURL</strong>: Update PURL.</li>
                    <li><strong class="highlight-black">REMOVE DUPLICATED PURL</strong>: If the same PURL is set, leave only the data with the shortest length of the download location and delete the duplicates.</li>
                    <li><strong class="highlight-black">REORDER GITHUB PRIORITY</strong>: If the download location contains "github.com" and the priority is not the first, change the priority.</li>
                    <li><strong class="highlight-black">REFINE ALL</strong>: Execute the above in order.</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

### 2. Check 3rd Party information  
{: .specific-title }  

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/partners</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query 3rd Party information.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">createDate</strong>: Query based on the creation date of the 3rd party (fromDate-toDate)</li>
                    <li><strong class="highlight-black">creator</strong>: Query based on the information of the person who created it</li>
                    <li><strong class="highlight-black">division</strong>: Query based on division information</li>
                    <li><strong class="highlight-black">partnerIdList</strong>: Query based on the 3rd party ID. Multiple entries can be input in list format</li>
                    <li><strong class="highlight-black">status</strong>: Query based on the status of the 3rd party</li>
                    <li><strong class="highlight-black">updateDate</strong>: Query based on the update date of the 3rd party (fromDate-toDate)</li>
                    <li><strong class="highlight-black">countPerPage</strong>: Number of items to be listed at once (default = 1000)</li>
                    <li><strong class="highlight-black">page</strong>: Page number to query (default = 1)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/partners/{id}/sbom/file</span></td>
            <td style="text-align: center;"><span class="highlight">FILE</span></td>
            <td>
                3rd party SBOM export - Download in file format.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> format</strong>: File format to extract</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: 3rd party ID of the target to query</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET ​/api​/v2​/partners​/{id}​/sbom/json-data</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                3rd party SBOM export - Received in JSON format.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: 3rd party ID of the target</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/partners/{id}/editors</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Add an editor to the 3rd party.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> emailList</strong>: Email information of the editors to be added</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: 3rd party ID of the target</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>


### 3. Check project information, upload OSS Report/Packaging, export/comparison of SBOM  
{: .specific-title }  

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/projects</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Retrieve information about the Project including the following items:<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">createDate</strong>: Query based on the date the Project was created (fromDate-toDate)</li>
                    <li><strong class="highlight-black">creator</strong>: Query based on the information of the person who created it</li>
                    <li><strong class="highlight-black">division</strong>: Query based on division information</li>
                    <li><strong class="highlight-black">modelName</strong>: Query based on the model name</li>
                    <li><strong class="highlight-black">modelNameExactYn</strong>: Set to true to retrieve only projects that exactly match the input model name</li>
                    <li><strong class="highlight-black">ossName</strong>: Retrieve the list of projects that use the entered OSS name</li>
                    <li><strong class="highlight-black">ossVersion</strong>: Retrieve the list of projects that use the entered OSS version</li>
                    <li><strong class="highlight-black">prjIdList</strong>: Query based on project ID. Multiple IDs can be input in list form</li>
                    <li><strong class="highlight-black">prjName</strong>: Query based on the project name</li>
                    <li><strong class="highlight-black">prjNameExactYn</strong>: Set to true to retrieve only projects that exactly match the input project name</li>
                    <li><strong class="highlight-black">status</strong>: Query based on the status of the Project</li>
                    <li><strong class="highlight-black">updateDate</strong>: Query based on the date the Project was modified (fromDate-toDate)</li>
                    <li><strong class="highlight-black">countPerPage</strong>: Number of items to be listed at once (default = 1000, max = 1000)</li>
                    <li><strong class="highlight-black">page</strong>: Page number to query (default = 1)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                API for Project Creation. The generated project ID will be returned.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">additional Information</strong>: Additional information about the project</li>
                    <li><strong class="highlight-black">distributionSite</strong>: Select the distribution site (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">distributionType</strong>: Select the distribution type (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">networkServerType</strong>: Select whether it is a network server</li>
                    <li><strong class="highlight-black">noticeType</strong>: Select the type of notice (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">noticeTypeEtc</strong>: If it is Platform-generate, select the type (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> osType</strong>: Select the OS type (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">osTypeEtc</strong>: Additional OS type information</li>
                    <li><strong class="highlight-black">priority</strong>: Select priority based on the urgency of the project (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> prjName</strong>: Project name</li>
                    <li><strong class="highlight-black">prjVersion</strong>: Project version</li>
                    <li><strong class="highlight-black">publicYn</strong>: View Permission information (Y: Everyone, N: Creator & Editor) (default = Y)</li>
                    <li><strong class="highlight-black">userComment</strong>: User comment</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Update basic information for a Project.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black">additionalInformation</strong>: Additional information about the project</li>
                    <li><strong class="highlight-black">distributionSite</strong>: Select the distribution site (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">distributionType</strong>: Select the distribution type (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">networkServerType</strong>: Select whether it is a network server (Y: YES, N: NO)</li>
                    <li><strong class="highlight-black">noticeType</strong>: Select the type of notice (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">noticeTypeEtc</strong>: If it is Platform-generate, select the type (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">osType</strong>: Select the OS type (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">osTypeEtc</strong>: Additional OS type information</li>
                    <li><strong class="highlight-black">priority</strong>: Select priority based on the urgency of the project (input as /api/v2/codes value)</li>
                    <li><strong class="highlight-black">prjName</strong>: Project name</li>
                    <li><strong class="highlight-black">prjVersion</strong>: Project version</li>
                    <li><strong class="highlight-black">userComment</strong>: User comment</li>
                </ul>
                <p><strong>※ Note</strong></p>
                <ul class="description-list">
                    <li><strong class="highlight-black">Items handled by separate APIs</strong>: Model Information(updateModelList API), Edit Permission(addPrjEditor API), Security Person / Security Mail(Security-related APIs)</li>
                    <li><strong class="highlight-black">Response note</strong>: If there is no target to change or no status change (no-change), history/comment/mail content is not changed</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/projects/models</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                 Query model information for the Project.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> prjIdList</strong>: Information of the project IDs to be queried. Multiple IDs can be input in list form.</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">DELETE /api/v2/projects/{id}</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Delete project (Only projects that have not been distributed can be deleted).<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/projects/{id}/sbom/compare-with/{compareId}</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Project SBOM Compare.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> compareId</strong>: Project ID to be compared</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Reference project ID</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/projects/{id}/sbom/file</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Project SBOM export - Download in file format.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> format</strong>: File format to be extracted</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black">saveFlag</strong>: Choose whether to update the SBOM based on the information at the time of API execution (default = Y)</li>
                </ul>
            </td>
        </tr>
       <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/projects/{id}/sbom/json-data</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Project SBOM export - Received in JSON format.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black">saveFlag</strong>: Choose whether to update the SBOM based on the information at the time of API execution (default = Y)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/editors</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Add an editor to the project.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> emailList</strong>: Email information of the editors to be added</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/models</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Update the project's Model information through a list of model information strings.<br>
                (Note: This will only add models; they will not be distributed. If distribution is needed after adding model information, please go to the Distribution tab and proceed with distribution.)<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> modelListToUpdate</strong>: Model information string list (format: MODEL_NAME|Category|Release Date)<br>- ex. MODEL_NAME|ETC > Etc|20220428</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST ​/api​/v2​/projects​/{id}​/models​/upload</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Update the project's Model information using a Model List Excel file.<br>
                (Note: This will only add models; they will not be distributed. If distribution is needed after adding model information, please go to the Distribution tab and proceed with distribution.)<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> modelReport</strong>: Excel file of the Model List: Project > Project Information tab > Click the Download button</li>
                </ul>
                <img src="images/Model_list_excel.png" alt="Model List Excel File" style="max-width: 100%; height: auto;">
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/projects/{id}/notice</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Notice for receiving files for the project ID<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/packages</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Upload a package file to the project.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">packageFile</strong>: Package file to be uploaded</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black">verifyFlag</strong>: Choose whether to verify the uploaded file (default = N)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight"><span style="color: red;">(LGE only)</span>POST /api/v2/projects/{id}/platform/reports</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Upload report file to Android/Yocto(Platform-generate) project<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> notice</strong>: Notice file to be uploaded</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> ossReport</strong>: OSS Report file to be uploaded</li>
                    <li><strong class="highlight-black">comment</strong>: User comment for the report file</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> resetFlag</strong>: Whether to reset existing entered information when uploading the file (default = Y).
                        <ul><li> Note: Even when resetFlag=N, only the most recently uploaded Report and Notice files are retained.</li></ul>
                    </li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> sbomSave</strong>: Update SBOM tab (default = "Y")</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight"><span style="color: red;">(LGE only)</span>POST /api/v2/projects/{id}/platform/reset</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Reset the data in Android/Yocto(Platform-generate) Project > Identification.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
          <td><span class="highlight"><span style="color: red;">(LGE only)</span>GET /api/v2/projects/{id}/platform/supplement-notice</span></td>
          <td style="text-align: center;"><span class="highlight">FILE</span></td>
          <td>
              Downloads the Supplement NOTICE file of a Platform-generate (Android/Yocto) project.<br><br>
              <ul class="description-list">
                <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong> : Target project ID</li>
                <li><strong class="highlight-black">noticeOutputType</strong> : Format of the notice to download (Enter one of the following)
                  <ul>
                    <li><code>ONE_FILE</code> : Downloads all notices in one HTML file</li>
                    <li><code>BY_BINARY</code> : Generates NOTICE files by binary path and downloads them in a single ZIP file</li>
                  </ul>
                </li>
              </ul>
          </td>
        </tr>
        <tr style="background-color: white;">
          <td><span class="highlight">POST /api/v2/projects/{id}/reports</span></td>
          <td style="text-align: center;"><span class="highlight">JSON</span></td>
          <td>
            Reads multiple sheets from a single Excel file and registers OSS components for dep/src/bin tabs at once (Multi-sheet)<br><br>
            <ul class="description-list">
              <li><strong class="highlight-black"><span style="color: red;">(required)</span> ossReport</strong>: Excel file to upload (max 15MB)</li>
              <li><strong class="highlight-black"><span style="color: red;">(required)</span> tabSheetMapping</strong>: JSON mapping tabs and sheet names <br>
                - Example: <code>{"src":["SRC_FL_Source"],"dep":["DEP_FL_Dependency"],"bin":["BIN_FL_Binary"]}</code>
              </li>
              <li><strong class="highlight-black">comment</strong>: Additional description upon upload</li>
              <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Project ID to upload the report file</li>
            </ul>
          </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/security-mail</span></td>
            <td style="text-align: center;"><span class="highlight">-</span></td>
            <td>
                Update whether to receive Vulnerability emails for the project.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> secMailYn</strong>: Security Enable (Y: Enable, N: Disable)</li>
                    <li><strong class="highlight-black">secMailDesc</strong>: Reason for setting to Disable (required when secMailYn is N)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/security-person</span></td>
            <td style="text-align: center;"><span class="highlight">-</span></td>
            <td>
                <br> Update the recipients of security emails from FOSSLight Hub with creatorand editors. <br>
                (LGE Only) Update the assignee of issues created in PSMS.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> userId</strong>: User ID (Only registered user in FOSSLight Hub)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/projects/{id}/security/json-data</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query security vulnerability information detected in the project in JSON format<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black">tabName</strong>: Target tab name. Default is all
                                                                          (all/ fullDiscovered/ needToResolve)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/{tab_name}/oss-load</span></td>
            <td style="text-align: center;"><span class="highlight">-</span></td>
            <td>
                Load open-source information reviewed in previous projects into the project (Only projects with identification confirmed can be loaded).<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black">prjToLoad</strong>: Project ID to load (input if the search condition is id)</li>
                    <li><strong class="highlight-black">prjNameToLoad</strong>: Project name to load (input if the search condition is name)</li>
                    <li><strong class="highlight-black">prjVersionToLoad</strong>: Project version to load (input if the search condition is name)</li>
                    <li><strong class="highlight-black">resetFlag</strong>: Whether to reset existing entered information when loading (default = Y). N - Append while maintaining existing OSS Table entries</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> searchCondition</strong>: Criteria for searching the project to load</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> tab_name</strong>: Target tab name (bin/dep/src)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/{tab_name}/reports</span></td>
            <td style="text-align: center;"><span class="highlight">-</span></td>
            <td>
                Upload an open-source analyzed report file to the project.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">ossReport</strong>: Report file to be uploaded</li>
                    <li><strong class="highlight-black">comment</strong>: User comment</li>
                    <li><strong class="highlight-black">sbomSave</strong>: Save SBOM tab </li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black">resetFlag</strong>: Whether to reset existing entered information when uploading the file (default = Y). N - Append while maintaining existing OSS Table entries</li>
                    <li><strong class="highlight-black">sheetNames</strong>: If you want to update specific sheet names from the uploaded report file, input here. If not entered, information will be loaded based on the default prefixes DEP, SRC, BIN. Multiple sheets can be entered, separated by commas.</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> tab_name</strong>: Target tab name</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/{tab_name}/reset</span></td>
            <td style="text-align: center;"><span class="highlight">-</span></td>
            <td>
                Reset the tab selected in Project > Identification.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> tab_name</strong>: Target tab name</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/projects/{id}/{step}/review-requests</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Requests a review for a specific step (Identification, Packaging) of a project.<br><br>
                <ul class="description-list">
                  <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong> : Target project ID</li>
                  <li><strong class="highlight-black"><span style="color: red;">(required)</span> step</strong> : The step to request a review (Currently, only 'identification' is functional; 'packaging' will be supported in the future)</li>
                  <li><strong class="highlight-black">comment</strong> : User comment to be left upon request</li>
                </ul>
                ※ <strong>Warning:</strong> If a Red warning exists when requesting the identification step, the request will fail with an error message. (Requests can be made by ignoring Blue warnings)
            </td>
        </tr>
    </tbody>
</table>


### 4. Check Vulnerability information  
{: .specific-title }  

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr style="background-color: white;">
          <td><span class="highlight">GET /api/v2/discovered-cves</span></td>
          <td style="text-align: center;"><span class="highlight">JSON</span></td>
          <td>
            Search CVE ID list based on the sent vulnerability email.<br><br>
            <ul class="description-list">
              <li><strong class="highlight-black"><span style="color: red;">(required)</span> sendDate</strong>: Send Date (YYYY-MM-DD)</li>
              <li><strong class="highlight-black">isAfterDate</strong>: true to search from this date onward, false to search only this date (default = false)</li>
            </ul>
          </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/max-vulnerabilities</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Check the maximum score and CVE ID by OSS Name and Version.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> OSS Name</strong>: Name of the open source to query</li>
                    <li><strong class="highlight-black">OSS Version</strong>: Version of the open source to query</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/vulnerabilities</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query the CVE ID, CVSS Score, CVE ID Link, and OSS Information (OSS Name, OSS Version and Nickname) by OSS Name and Version or CVE ID.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">cveId</strong>: CVE ID to query</li>
                    <li><strong class="highlight-black">ossName</strong>: Name of the open source to query</li>
                    <li><strong class="highlight-black">ossVersion</strong>: Version of the open source to query</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

### 5. Create Self-Check and register OSS Report  
{: .specific-title }  

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/selfchecks</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Create a Self-Check Project and receive the generated Self-Check ID.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> prjName</strong>: Self-Check project name</li>
                    <li><strong class="highlight-black">prjVersion</strong>: Self-Check project version</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/selfchecks/{id}</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query the Self-Check project.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Self-Check project ID to query</li>
                </ul>
            </td>
        </tr>
       <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/selfchecks/{id}/sbom/file</span></td>
            <td style="text-align: center;"><span class="highlight">FILE</span></td>
            <td>
                Download the result file exported from Self-Check.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Self-Check project ID to query</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/selfchecks/{id}/editors</span></td>
            <td style="text-align: center;"><span class="highlight">-</span></td>
            <td>
                Add editors to Self-Check.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> emailList</strong>: Email information of the editor to add</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target project ID</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight">POST /api/v2/selfchecks/{id}/report</span></td>
            <td style="text-align: center;"><span class="highlight">-</span></td>
            <td>
                Upload the analyzed open source report file to Self-Check.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">ossReport</strong>: Report file to upload</li>
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> id</strong>: Target Self-Check project ID</li>
                    <li><strong class="highlight-black">resetFlag</strong>: Whether to reset existing information when uploading the file. N - Append to the existing OSS Table without resetting (default = Y)</li>
                    <li><strong class="highlight-black">sheetNames</strong>: If you want to update specific sheet names from the report file to upload, enter them here. If not entered, information will be fetched based on the default prefixes DEP, SRC, BIN. Multiple sheets can be entered separated by commas (,).</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>

### 6. Check the value of the code used when using API  
{: .specific-title }  

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/codes</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query the list of values for the following parameters to be used when creating a project and querying 3rd Party in Self-Check.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black"><span style="color: red;">(required)</span> codeType</strong>: Enter the abbreviation for the category of the code you want to query.</li>
                    <ul>
                        <li>Division: DIV</li>
                        <li>OS Type: OS</li>
                        <li>Distribution Type: DSTT</li>
                        <li>Distribution Site: DSTS</li>
                        <li>Notice Type: NOTI</li>
                        <li>Notice Platform: NP</li>
                        <li>Priority: PRI</li>
                    </ul>
                    <li><strong class="highlight-black">detailValue</strong>: Input among the values in the category (codeType).</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>


### 7. Check Binary DB  
{: .specific-title }  

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr style="background-color: white;">
            <td><span class="highlight">GET /api/v2/binaries</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query based on the following information from the Binary DB.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">Binary Name</strong></li>
                    <li><strong class="highlight-black">Checksum</strong></li>
                    <li><strong class="highlight-black">TLSH</strong></li>
                    <li><strong class="highlight-black">License</strong></li>
                    <li><strong class="highlight-black">Download Location</strong></li>
                    <li><strong class="highlight-black">OSS Name</strong></li>
                    <li><strong class="highlight-black">OSS Version</strong></li>
                    <li><strong class="highlight-black">Project Name</strong></li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>


### 8. Compliance Status  
{: .specific-title }  

<table>
    <thead>
        <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
            <th scope="col" style="width: 250px; padding: 5px;">API</th>
            <th scope="col" style="width: 80px; text-align: center; white-space: nowrap; padding: 5px;">Response<br>format</th>
            <th scope="col" style="width: 700px; text-align: center; padding: 5px;">Description</th>
        </tr>
    </thead>
    <tbody>
       <tr style="background-color: white;">
            <td><span class="highlight"><span style="color: red;">(LGE only)</span>POST /api/v2/compliance/3rdparty-status</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query 3rd Party Status using the 3rd Party creation date and Division.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">division</strong>: Enter the value from /api/v2/codes</li>
                    <li><strong class="highlight-black">schEndDate</strong>: Search range (based on creation date)</li>
                    <li><strong class="highlight-black">schStartDate</strong>: Search range (based on creation date)</li>
                </ul>
            </td>
        </tr>
        <tr style="background-color: white;">
            <td><span class="highlight"><span style="color: red;">(LGE only)</span>POST /api/v2/compliance/product-status</span></td>
            <td style="text-align: center;"><span class="highlight">JSON</span></td>
            <td>
                Query Product Status using the Project creation date, Model release date, and Division.<br><br>
                <ul class="description-list">
                    <li><strong class="highlight-black">division</strong>: Enter the value from /api/v2/codes</li>
                    <li><strong class="highlight-black">modelDistributedEndDate</strong>: Search range (based on distribution date)</li>
                    <li><strong class="highlight-black">modelDistributedStartDate</strong>: Search range (based on distribution date)</li>
                    <li><strong class="highlight-black">modelListInfo</strong>: Search for model information</li>
                    <li><strong class="highlight-black">schEndDate</strong>: Search range (based on creation date)</li>
                    <li><strong class="highlight-black">schStartDate</strong>: Search range (based on creation date)</li>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
<br><br><br>  

## HTTP Status Code 
{: .left-bar-title } 
The following table provides the HTTP status codes and representative error types returned by the APIs. For detailed error information, check the API response.

<table style="width: 100%; table-layout: fixed;">
  <thead>
    <tr style="background-color: #F0F0F0; color: black; font-weight: bold;">
      <th scope="col" style="width: 15%; text-align: center; padding: 8px;">HTTP Status Code</th>
      <th scope="col" style="width: 30%; padding: 8px;">Description</th>
      <th scope="col" style="width: 55%; padding: 8px;">Representative Error Types</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>200</strong></td>
      <td style="vertical-align: top; padding: 8px;">OK (Success)</td>
      <td style="vertical-align: top; padding: 8px;">API-specific response data</td>
    </tr>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>400</strong></td>
      <td style="vertical-align: top; padding: 8px;">Bad Request</td>
      <td style="vertical-align: top; padding: 8px;">
        <ul class="description-list">
          <li>Invalid parameter</li>
          <li>Missing required parameter</li>
          <li>Missing multipart file parameter</li>
          <li>Bean Validation failure</li>
          <li>Constraint violation</li>
        </ul>
      </td>
    </tr>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>401</strong></td>
      <td style="vertical-align: top; padding: 8px;">Unauthorized</td>
      <td style="vertical-align: top; padding: 8px;">
        <ul class="description-list">
          <li>User does not exist</li>
          <li>Invalid token</li>
        </ul>
      </td>
    </tr>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>403</strong></td>
      <td style="vertical-align: top; padding: 8px;">Forbidden</td>
      <td style="vertical-align: top; padding: 8px;">
        <ul class="description-list">
          <li>No permission</li>
          <li>No project access permission (VIEW or EDIT)</li>
        </ul>
      </td>
    </tr>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>404</strong></td>
      <td style="vertical-align: top; padding: 8px;">Not Found</td>
      <td style="vertical-align: top; padding: 8px;">
        <ul class="description-list">
          <li>Resource not found</li>
          <li>Project not found</li>
        </ul>
      </td>
    </tr>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>413</strong></td>
      <td style="vertical-align: top; padding: 8px;">Payload Too Large</td>
      <td style="vertical-align: top; padding: 8px;">File size exceeded</td>
    </tr>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>422</strong></td>
      <td style="vertical-align: top; padding: 8px;">Unprocessable Entity</td>
      <td style="vertical-align: top; padding: 8px;">
        <ul class="description-list">
          <li>Project type error</li>
          <li>Data validation error</li>
        </ul>
      </td>
    </tr>
    <tr style="background-color: white;">
      <td style="text-align: center; vertical-align: top; padding: 8px;"><strong>500</strong></td>
      <td style="vertical-align: top; padding: 8px;">Internal Server Error</td>
      <td style="vertical-align: top; padding: 8px;">
        <ul class="description-list">
          <li>Unknown error</li>
          <li>File ID generation failure</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
