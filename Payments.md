A *payment* is a subsection of an associated [donation](https://github.com/cdale77/staffnet2/wiki/Donations) and indicates an instance when a monetary transaction was attempted.

Most donations will simply have one payment attached to it, however, there are two primary scenarios where a donation will have multiple payments:
  1. Upon recapturing a donation where the original payment declines
  2. Sustaining donations

In both these cases, the only other way to capture the amount of money promised would be to create another donation.  However, doing so warps that person's donation history, making it seem like they give more frequently than they actual do.

#### Payment Components
* Basic Information - The name of the supporter that made the payment, the date, amount and source of the original donation
* Amount - The actual amount of this particular payment
* Type - The medium that the payment was made (e.g., cash, check or credit)
* [Payment Profile](https://github.com/cdale77/staffnet2/wiki/Payment-Profiles) - Indicates which card in Authorize.net the payment was made with
* Auth code - The Authorization Code for the transaction within Authorize.net
* CIM payment profile - The credit card profile on Authorize.net's end.  Is connected with the appropriate Staffnet Payment Profile
* Supporter CIM ID - The ID number of the supporter's profile within Authorize.net
* Result - Indicates whether the money from the transaction was actually captured or not
* Status - Indicates if the donation was processed or not
* Deposited at - The date when the captured money was deposited
* Receipt sent at - The date and time when the automatically-generated donation receipt was sent to the supporter
* Created at - The date and time the payment was created
* Updated at - The date and time the payment was last updated

#### Creating a New Payment

To create a new payment, you must first have a Donation record to whom that payment will belong.  On the Donation Profile, click the "New payment" button on the right side of the page.  Enter the payment type, payment profile and any notes about the payment, and click the blue "Create Payment" button at the bottom.