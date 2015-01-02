A *donation* is a record that indicates an instance when a [supporter](https://github.com/cdale77/staffnet2/wiki/Supporters) makes a financial contribution to the organization.  Donations can come from a variety of sources, and can take many forms.  Staffnet is capable of logging nuanced information about each donation such as under what setting and with what medium the transaction was made.  Donations are made up of individual [payments](https://github.com/cdale77/staffnet2/wiki/Payments).

#### Donation Components
* Basic Information - The date the donation was made and the amount it was made for
* Donation Type - The monetary medium the donation was made with
  * E.g., Cash, Check, Credit Card
* Sustainer Frequency - If the donation is a sustaining one, this indicates the frequency of each charge
  * E.g., if a donor agrees to give $60 every three months, then the "Amount" is "60" while the "Sustainer Frequency" is "Quarterly."
* [Payment Profile](https://github.com/cdale77/staffnet2/wiki/Payment-Profiles) - Indicates which credit card in Authorize.net the donation will be charged to
* Notes - Any additional notes one may want to make about the donation
* Source - Under what setting the donation was made
  * E.g., over a phone interaction, from an event

#### Accessing Donations
There are 3 primary ways to access donations: finding the donation itself, finding the associated shift, or finding the associated supporter.

##### Finding the Donation Itself
  1. Click the "Donations" tab at the top of the page
  2. Click the "All Donations" button
    * Note: The "All Donations" page lists 4 pages of the most recent Donations
      * If you can find the donation you want in this list, click "details" on the right side of that donation's row to go to the Donation Profile, or click "edit" to go to the "Edit donation" page.
  3. Search for the donation you want:
    * Click the left drop-down menu at the top to select which field you want to search by.
      * Click "Add condition" to narrow your search further
  4. Click the drop-down menu in the middle to select the specificity of your search.
      * "contains" will return any record in the chosen field that contains what you searched, and is not case sensitive.
      * "equals" will return any record in the chosen field that is exactly what you search, and IS case sensitive.
  5. When your search has returned the donation you want, click either "details" or "edit" to enter the appropriate page.

##### Finding the Associated Shift
If you know that the donation you seek is attached to a particular shift, then you can access the donation by finding that shift.

##### Finding the Associated Supporter
Similarly, if you know that the donation belongs to a particular supporter, you can access the donation by finding that supporter.

Alternatively, if you know the Donation ID, you can go to the donation profile by entering it in this URL: https<nolink>://staffnet2.herokuapp.com/admin/donations/[donation_id_number]

#### Creating a New Donation
To create a new donation, you must first have a Supporter record to whom that donation will belong.  If that supporter is not yet in Staffnet, it must be created before the donation can be entered.  On the Supporter Page of the supporter making the donation, click the "New donation" button on the right side of the page.  Enter the appropriate information, and then click the blue "Create Donation" button at the bottom.