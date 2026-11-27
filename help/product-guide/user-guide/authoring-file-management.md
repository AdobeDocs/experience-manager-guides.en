---
title: Manage files and folders
description: Learn how to manage files and folders in AEM Guides. Copy and paste, drag and drop, delete, move files and folders in bulk, and search DITA content.
exl-id: e5b44286-7ac3-49e4-9e6f-7bc8ae2fc935
feature: Content Management
role: User
TQID: 'https://experienceleague.adobe.com/mI3V4UN3L9sHBCY89xOyOmR5UANb0Ko7Fg1CWi4Tkhc'
product_v2:
  - id: fae5e35a-80c9-4b94-9352-1a060a6aab1d
    internal-label: Experience Manager Guides
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a3bd6397-2eb2-4908-a61c-226e26855dca
    internal-label: Publishing
  - id: ab01a588-7dea-43f2-a699-0b3f128465d6
    internal-label: Authoring
  - id: cb8c6a2a-3c38-4e40-867c-756f8c36bb0e
    internal-label: Configuration
  - id: 2afda568-c433-5cad-ab97-19b8847286b0
    internal-label: Content Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Manage files and folders {#id2116G0L08XA}

This section explains how Adobe Experience Manager Guides handles the basic file operations, such as copy, paste, drag-and-drop, and delete files. The following scenarios are possible:

## Copy and paste files 

**If the file has human readable filename**

-   *If the file with the same name does not exist in the destination folder*: A new copy of the file is created and a UUID is also assigned to it. Here, the file name is same as the original file name.
-   *If the file with the same name already exists in the destination folder*: A new copy of the file is created with a suffix \(like filename0.extension\). A UUID is also assigned to the newly created file.


**If the filename is based on a UUID pattern**

-   *If the file with the same name does not exist in the destination folder*: A new copy of the file is created and a new UUID is also assigned to it at the new location. Here, the file name is same as the UUID.
-   *If the file with the same name already exists in the destination folder*: A new copy of the file is created and a new UUID is also assigned to it. The file name is same as the UUID.

## Copy and paste folders 

**Copy and paste folder at the same location**

-   *The folder has files with human readable filenames*: A new copy of the folder is created with a suffix \(like foldername0\). A new UUID is also assigned to the files within the folder. However, there is no change in the file names.

-   *The folder has files with filenames based on a UUID pattern*: A new copy of the folder is created with a suffix \(like foldername0\). A new UUID is also assigned to all files within the new folder. The file names are also changed; the file names are same as the new UUID.


**Copy and paste folder at different location**

-   *The folder has files with human readable filenames*: A new copy of the folder is created and a new UUID is also assigned to all files within the folder at the new location. Here, there is no change in the folder or file names.

-   *The folder has files with filenames based on a UUID pattern*: A new copy of the folder is created with the same name as the original folder. A new UUID is also assigned to all files within the new folder. The file names are also changed; the file names are same as the new UUID.

**Success message and notification**

The copy-paste operation for folders in the Assets UI runs asynchronously in the background, allowing you to continue working while the system processes the request. A pop-up message is displayed to indicate the process has been initiated.   

![](images/copy-folders-success-popup.png){width="350"}

Once the operation is complete, a success or failure notification is triggered to indicate whether the operation was successful or failed.

![](images/copy-folders-success-notification.png){width="650"}


## Drag-and-drop files 

**Drag-and-drop with human readable filenames**

-   *Drag-and-drop at the same location*: You are given the options to **Overwrite Existing File\(s\)**, **Keep Both File\(s\)**.

    ![](images/uuid-human-readable-drag-drop-same-location.PNG){width="650" align="center"}

    If you choose the **Overwrite Existing File\(s\)** option, then the file that is being uploaded replaces the current working version of the existing file at the original location. The UUID is not created or changed.

    If you choose the **Keep Both File\(s\)** option, a new copy of the file is created with a suffix \(like filename0.extension\). A new UUID is also assigned to the newly copied file.

    >[!NOTE]
    >
    >The <i>Note: A new version will be created for the uploaded file.</i> message appears when your administrator enables the **Create new Version for Uploaded File (create.ver.new.content)** feature. When this feature is enabled, a new version is created for the uploaded file. If the option is disabled, no new version is created. For more information, view the [Create New Version for Uploaded File](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) section in the Version management article.
    

    If a file is already checked out for edits by another user, and you attempt to upload and overwrite the existing file, then it fails and displays an error.

    >[!NOTE]
    >
    >The **Overwrite Checked out File on Upload** feature must be disabled by your Administrator. If this feature is enabled, you can overwrite checked-out files. If the feature is not enabled, then a checked out file is prevented from being overwritten. For more details, view [Overwrite Checked out File on Upload](../install-conf-guide/version-management.md#overwrite-checked-out-file-on-upload) section in the Version management article.


-   *Drag-and-drop files at different location*: A new copy of the file is created and a new UUID is also assigned to it at the new location. Here, the file name is same as the original file name.


**Drag-and-drop with filenames based on a UUID pattern**

*Drag-and-drop file at the same location*: You are given the options to **Overwrite Existing File\(s\)**.

![](images/uuid-drag-drop-same-location.PNG){width="650" align="center"}

When the file is overwritten, there is no change in the file name or its UUID.

>The <i>Note: A new version will be created for the uploaded file.</i> message appears when your Administrator enables the **Create new Version for Uploaded File (create.ver.new.content)** feature. When this feature is enabled, a new version is created for the uploaded file. If the option is disabled, no new version is created. For more information, view the [Create New Version for Uploaded File](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) section in the Version management article.


*Drag-and-drop file at different location*: You are given the options to **Overwrite Existing File\(s\)**, **Move File\(s\) to New Location**.

![](images/uuid-drag-drop-different-location.PNG){width="650" align="center"}

If you choose the **Overwrite Existing File\(s\)** option, then the file that is being uploaded replaces the existing file at the original location. The UUID is not created or changed.

If you choose the **Move File\(s\) to New Location** option, then the existing file is moved to the current location and then it is overwritten with the file being uploaded. Moving a file to the new location does not break any existing references from or to the file.

>The <i>Note: A new version will be created for the uploaded file.</i> message appears when your Administrator enables the **Create new Version for Uploaded File (create.ver.new.content)** feature. When this feature is enabled, a new version is created for the uploaded file. If the option is disabled, no new version is created. For more information, view the [Create New Version for Uploaded File](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) section in the Version management article.
## Move files in bulk {#move-files-bulk}

Experience Manager Guides comes with the Bulk Move Tool that helps an administrator to move a folder having large number of files from one location to another. This tool can easily move files within one or more folders into a different folder in your Adobe Experience Manager repository. One of the major features of this tool is that it not only moves a large number of files, but it also maintains the references to and from the files being moved. You can tweak the number of files that you can move in batches without hampering the authoring and publishing tasks.

>[!NOTE]
>
> The Bulk Move Tool works only at folder-level. If you want to move individual topic or map files, then use the regular move tool from Adobe Experience Manager's Assets UI.

Here are some of the features provided by the Bulk Move Tool:

-   You can tweak the number of files to process in each batch. This might require you to run a few tests before arriving at an optimal number that your system can easily handle.
-   Authoring and publishing services run smoothly without any interruption from the move operation.
-   Have compete control over the time interval in-between subsequent \(running of\) batch processes. This time interval ensures that the post-processing operation is completed before starting the next batch of files.

-   Auto-handling of folders with same name. This feature ensures that even if there are folders with same name being move, they are not overwritten.

-   Auto-handling of references to and from the files being moved.


You must consider the following points before running the batch process:

-   If you plan to move topics that are currently under review, you must close the review process on all such topics before moving them. Not closing the review task will break the review process.
-   You must run only a single bulk move operation on the system at any time. This ensures proper handling of references to and from the topics being moved.


To move files in bulk, perform the following steps:

1.  Select the Adobe Experience Manager logo at the top and choose **Tools**.
1.  Select **Guides** from the list of tools.
1.  Select the **Bulk Move Tool** tile. 
1. The Bulk Move Tool page is displayed based on your setup. Provide the following details on the **Bulk Move Tool** page:

    <details>
        
    <summary> Cloud Services and On-premise UUID-based file system </summary>

    ![](images/bulk-move-tool-uuid.png){width="650" align="center"}

    >[!TIP]
    >
    > Select <img src="images/info-icon.svg" width="25">   near any field  to view more details about it. 
    

    -   **Add suffix to duplicate folders**: In case you are moving folders that have same name, then you must select this option. For example, in the previous screenshot, the **Source path** contains the name of folders to move. The folder named topic exists at two different locations — test-A and test-B. When you select this option, then the folders will move successfully. The first moved folder will be named topic whereas the second folder will be named topic0. The move operation adds a suffix in sequential series \(0, 1, 2, and so on\) to the folders with the same name.

        If you are moving folders with the same name without selecting this option, then the operation will abort with a message.

    -   **Source path\(s\)**: Specify the location of folders that you want to move. 
       
         - Select  **Browse Folder**  <img src="images/browse-folder-icon.svg" width="25">    to open the **Select path** dialog. Select the folders you want to move and choose **Select** to complete the process. You can select multiple folders placed at different locations in the path browser. The path of the selected folders will be retained, allowing you to easily review or modify them when you reopen the dialog.

        - You can also type or copy and paste the source location. Press Enter to add the folder to the list. 

            The selected folders are listed along with their path. Hover over the folder tag to view the complete path.
        - You can also remove any folder by selecting **Remove** <img src="images/remove-folder.svg" width="25"> near the folder.


    -   **Destination path**: Specify the location where you want to move the source folders.

        - Select  **Browse Folder** <img src="images/browse-folder-icon.svg" width="25"> to open the browse file dialog. Select the location where you want to move the source folders. and choose Select to complete the process.
        - You can also type or copy and paste the destination path. 

        The selected folder is displayed along with its path in the text box. 


    -   Select **Bulk move**.

        The system starts moving files from the source to destination location. Once the process completes, a summary of the move process is shown at the right of the page.

        ![](images/bulk-move-summary-uuid.png){width="650" align="center"}

    </details>

    <details>
        
    <summary> On-premise non-UUID-based file system </summary>

    ![](images/bulk-move-tool-non-uuid.png){width="650" align="center"}

    >[!TIP]
    >
    > Select <img src="images/info-icon.svg" width="25">   near any field  to view more details about it. 

    - **Batch size**: Specify the number of files to move in a single batch. The default values if 50 files.
    - **Sleep interval (seconds)**: Specify the time in seconds that the process will wait before starting the next batch. During this sleep time interval, the system fixes the references to and from the moved files. The default sleep interval is 60 seconds.


    -   **Add suffix to duplicate folders**: In case you are moving folders that have same name, then you must select this option. For example, in the previous screenshot, the **Source Path** contains the name of folders to move. The folder named topic exists at two different locations — test-A and test-B. When you select this option, then the folders will move successfully. The first moved folder will be named topic whereas the second folder will be named topic0. The move operation adds a suffix in sequential series \(0, 1, 2, and so on\) to the folders with the same name.

        If you are moving folders with the same name without selecting this option, then the operation will abort with a message.

    -  **Update references of checked out files**: If you are moving folders containing checked out files, then it is recommended to select this option. If you select this option, then all files that are checked out will be saved and checked in with a new revision. This new revision is then moved to the destination location.  

        If you do not select this option, then the checked out files are moved to the destination folder in the same checked out status. However, there could be some loss of data in this moving process.
    

    -   **Source path\(s\)**: Specify the location of folders that you want to move. 
        
        - Select  **Browse Folder**  <img src="images/browse-folder-icon.svg" width="25">    to open the **Select path** dialog. Select the folders you want to move and choose **Select** to complete the process. You can select multiple folders placed at different locations in the path browser. The path of the selected folders will be retained, allowing you to easily review or modify them when you reopen the dialog.

        - You can also type or copy and paste the source location. Press Enter to add the folder to the list. 
            
            The selected folders are listed along with their path. Hover over the folder tag to view the complete path.
        - You can also remove any folder by selecting **Remove** <img src="images/remove-folder.svg" width="25"> near the folder.


    -   **Destination path**: Specify the location where you want to move the source folders.

        - Select  **Browse Folder** <img src="images/browse-folder-icon.svg" width="25"> to open the browse file dialog. Select the location where you want to move the source folders. and choose Select to complete the process.
        - You can also type or copy and paste the destination path. 

             The selected folder is displayed along with its path in the text box. 
             
    -   Select **Bulk move**.     

         The system starts moving files from the source to destination location. Once the process completes, a summary of the move process is shown at the right of the page.
        ![](images/bulk-move-summary-non-uuid.png){width="650" align="center"}
 </details>

## Search DITA content 

By default, Adobe Experience Manager does not recognize DITA content, thus, it doesn't provide any mechanism to search DITA content within its repository. Experience Manager Guides adds a layer on top of Adobe Experience Manager, which enables Adobe Experience Manager to understand and process DITA content. The Search DITA content feature in Experience Manager Guides allows you to search for DITA content within Adobe Experience Manager repository.

>[!NOTE]
>
>Your system administrator can configure the **DITA Element** search component and then you can use the feature from the Adobe Experience Manager Assets UI. For more details view, *Add DITA Element search component in Assets UI* section in Install and configure Adobe Experience Manager Guides as a Cloud Service.

Using the search feature, you can:

-   Search for DITA content based on an element value; for example, `author`= xml
-   Search for DITA content based on an attribute value; for example, `@platform`= windows
-   Use a combination of DITA element and attribute value; for example, `author`= xml `AND` `@platform`= windows

Perform the following steps to search for DITA content within Adobe Experience Manager repository:

1.  Open the Assets UI.

1.  In the left rail, select **Filters**.

    ![](images/left-rail-filter.png){width="450" align="center"}

    The content filtering options are shown in the left rail. You will also find the filtering option—DITA Element, which is used to filter DITA content.

    ![](images/dita-element-search.png){width="450" align="center"}

1.  *\(Optional\)* In the **Select Search Directory** field, browse for the location that you want to search in.

1.  In the **DITA Element** filter, provide the **Element Name**, **Attribute**, and a value that you want to search for. For example, to search for documents that have `author` element that is of `@type` creator you need to provide the information as shown in the following screenshot:

    ![](images/search-params.png){width="650" align="center"}

    The search criteria entered in the **DITA Element** filter is shown at the top of the search bar. The files matching the search criteria are shown in the **Search Results** area.

    Consider the following points while specifying the search criteria:

    -   To search for an exact phrase, enter the phrase in the Value field within quotes `"`phrase search`"`.
    -   You can add up to 3 DITA element search criteria.
    -   In case you specify multiple search criteria, then all of them will be combined using the AND logic.
    -   You cannot use wildcard character in your search criteria. For example, to search for platform \(attribute\) with value of Windows—you cannot specify \*form or Windo?s.

**Checkout status filter in search**

In addition to the DITA Element filter, Experience Manager Guides also lets you to search for content based on their checkout status. This is helpful when you want to quickly filter out files that are currently checked out by you and want to check them back in.

Perform the following steps to search for files based on their checkout status:

1.  Open the Assets UI.

1.  Select **Filter** in the left rail.
1.  Enter your search keyword in the Search bar.
1.  Apply the required filters from the left rail.

    For example, you can apply **Checkout Status** filter to show the checked out or checked in topics. You can further refine this list by choosing the user or group from the Checked Out By list.

    Your search result is displayed.


## Delete files 

Deleting files from Adobe Experience Manager repository is a restricted feature, which is controlled by your system administrator. Based on the configurations, deleting files could be restricted if they are:

-   Checked-out
-   Have incoming or outgoing references

You could also delete files only if you belong to a specific user group that has privileges to delete files.

>[!NOTE]
>
> For more details on the configurations on file management, view *Prevent deletion of checked out files* and *Prevent deletion of referenced files* sections in the Install and configure Adobe Experience Manager Guides as a Cloud Service.

If your administrator has given the file delete permission to all user, then the following message is displayed when you delete files containing references:

![](images/allow_unsafe_delete-force-delete.PNG){width="650" align="center"}

In this scenario, you can forcefully delete files without removing the incoming or outgoing references from the files.

If the delete permissions are given to a specific user group, then also the above message will appear for users belonging to that group. However, for other users, the following message is displayed:

![](images/allow_unsafe_delete_for_delete_assets_group.PNG){width="650" align="center"}

In this scenario, users won't be allowed to delete files until all incoming and outgoing references have been removed.

## Work with media and other non-DITA files

Non-DITA files, such as images, multimedia files, ZIP files, PDFs, and DOCX files, are an integral part of your content. While uploading and managing your content, you might also need to refer to the previous versions of these files.

Adobe Experience Manager Guides allows you to preview non-DITA files, view their version history, and manage version labels. You can use version labels to identify specific versions of files for content releases and baseline management.

You can manage the versions of non-DITA files through the Assets UI or directly from the Editor.

### Using the Editor

You can open non-DITA files directly in the Editor to preview their content and manage their versions without navigating to the Assets UI.

>[!NOTE]
>
> Non-DITA files such as images, multimedia files, ZIP files, PDFs, and DOCX files open in a non-editable mode in the Editor. You can view their versions and manage version labels, but you cannot modify their content directly from the Editor.


Perform the following steps to view and manage the version history and labels of a non-DITA file:

1. Open the **Editor** and navigate to the required non-DITA file in the Explorer.
2. Double-click the file to open it in the Editor.

   The file opens in a new tab and displays its preview. 
   
   >[!NOTE]
   >
   > For files that cannot be rendered, an available thumbnail or rendition is displayed in the Editor. If a preview is unavailable, an appropriate placeholder message is displayed.

   The current version information for the selected file is displayed in the [Toolbar](./web-editor-toolbar.md).

   ![](images/version-management-non-dita-files-editor.png){width="650" align="center"}

3. Select the **Menu** dropdown from the toolbar and choose one of the following options:

   - **Version history**: Opens the Version History dialog, where you can view the available versions of the file, along with their associated labels and comments. You can compare versions and revert to an earlier version. 

   - **Version label**: Opens the Version Label dialog, where you can select a version from the dropdown and view its associated labels. You can add or update version labels using the available options. The dialog also displays a preview of the selected file version, if available. 

   For more information, view the Version history and Version labels sections in [Toolbar in the Editor](./web-editor-toolbar.md#menu-dropdown).

4. Make the required changes to the version labels or review the version information.

### Using the Assets UI

Perform the following steps to view the version history of a non-DITA file,:

1.  Access the file in **Assets UI**.
1.  Select the file for which you want to view the version history.
1.  In the left rail, select **Version History** and select a version.
1.  You can also view the thumbnails of the different versions under Version History.

    For example, the version management option available for an image file is displayed as follows:

    ![](images/media-version-history-icon.png){align="center"}

    Similarly, version management option for a PDF file is displayed as follows:

    ![](images/pdf-version-management.png){align="center"}

1.  From the listed versions, select the one that you want to use as the base version and select **Preview Version**. The preview of the selected version is shown in the Version Preview window.

    ![](images/media-version-preview.png){width="650" align="center"}

You can also manage the version labels of the file from the Version History panel. 





**Parent topic:**[Manage content](authoring.md)
