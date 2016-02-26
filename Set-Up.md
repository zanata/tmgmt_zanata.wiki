## Set Up

### Enable translation for content types

To make each content type translatable, the publishing options for the content type must be set appropriately. To do so:

1. In the administration menu, navigate to "Structure" > "Content types".
2. Find the content type you wish to make translatable and open its edit page.
3. Change to the "Publishing options" tab
4. Under "Multilingual support, select "Enabled, with translation".
5. Click "Save content type"

![Content Type](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/2_content_type.png)

### Add languages

To allow translation, your site must have one or more languages enabled, in addition to the default language. To enable a language:

1. In the administration menu, navigate to "Configuration" > "Regional and language" > "Languages".
2. Open the "Add language" page
3. Select an existing language or enter details for a custom language.
4. Click "Add language" or "Add custom language"

![Enable Languages](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/3_languages.png)

### Enable the TMGMT Zanata plugin module

Once the code for the plugin module has been installed, enable the module. To do so, open "Modules" in the Administration menu, scroll to the "Translation Management" section, and ensure that "Zanata translator" is checked. Also ensure that TMGMT and its dependencies are checked. Click "Save configuration" to finalize the change.

### Cron

Set up cron to automatically fetch new translations from Zanata server every time it runs.
There are two separate ways to run Drupal's cron tasks:

#### Automated Cron
The automated cron system is compatible with all systems because it doesn't actually involve the system's cron daemon. It works by checking at the end of each Drupal request to see when cron last ran and, if it has been too long, processing the cron tasks as part of that request. The two down-sides are
cron tasks will only run when Drupal is processing requests, and 
the 'weight' (processing and memory) of running the cron tasks will be added to some arbitrary unknown page request, which may slow down those requests, which may slow down those requests, and has the potential to exceed memory limits on a complex site.

![Cron](https://raw.githubusercontent.com/sundeep-co-in/sundeep-co-in.github.io/source/source/images/tmgmt_zanata/4_cron.png)

#### External Cron
Create a cron job, or use some other external (to Drupal) method of triggering its cron tasks, such as an external cron job service like EasyCron or Cronless. This is the more reliable because it will always run on schedule. Note that if you create a cron job, you may want to disable the "automated cron" system entirely.

Easiest way to setup external cron it to add following in system crontab:

``0 * * * * wget -O - -q -t 1 http://{your_drupal_server}/cron.php``
	
This would run every hour. Replace {your_drupal_server} with the url of your server. 
