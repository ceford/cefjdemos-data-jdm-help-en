<!--
{
  "source": "https://docs.joomla.org/Help4.x:Extensions:_Update",
  "title": "Extensions: Update",
  "description": "", 
  "author": ""
}
-->

## Description

This page allows you to update installed extensions that provide an
update server. Live update of the extension occurs without the need to
manually upload and install the updated extension files. They are
obtained from the remote update server using standard HTTP connection
methods.

### Common Elements

Some elements of this page are covered in separate
Help articles:

* [Toolbars](jdocmanual?article=help/common-elements/toolbars).
* [List Filters](jdocmanual?article=help/common-elements/list-filters).
* [List Column Headers](jdocmanual?article=help/common-elements/list-column-headers).
* [List Item Ordering](jdocmanual?article=help/common-elements/list-ordering).
* [List Pagination](jdocmanual?article=help/common-elements/list-pagination).

## How to Access

- Select **System → Update Panel → Extensions** from the
  Administrator menu. Then to perform an update...
  - Select the checkbox of one or more items to update.
  - Select the **Update** button in the Toolbar.

## Screenshot

![Extensions update list](../../../en/images/extensions/extensions-update/01-update-list.png)

## Security Updates

From Joomla 5.4.9 and 6.2, a label below the name shows that an update fixes a security problem, and how serious that problem is:

- **Critical** or **High**: a red label. Install the update as soon as possible.
- **Medium** or **Low**: an orange label.

The label shows the most serious problem fixed since the version you have installed. That can be a problem fixed in an earlier version than the one now available.

The developer of the extension supplies this information. An update without a label can fix a security problem too.

## Tips

- Only extensions which support the Joomla! update system will be listed
  in this screen. If you use extensions which do not support the
  update system or you are not sure, consult the extension developer's
  website.
- It is important to keep your extensions up-to-date. Failure to do so
  may expose a vulnerability in your Joomla! installation which can be
  exploited by hackers.
- It is recommended to backup your Joomla! installation files and
  database before attempting to update extensions or the Joomla!
  installation itself. This will ensure that you can restore your
  Joomla! installation to its previous state if the update fails or
  causes unexpected results.
