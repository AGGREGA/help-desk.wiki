## **Receiving MO ​Notifications**

​​Every valid keyword answer from ​a recipient, it will forward it ​to this ​URL​ set on the campaign​.

  - ​​We highly recommend that to receive ​MO's ​answers customers ​insert an HTTPS URL​ on the field ​**URL MO notification.**
  - Request will be done using the​ **GET** method​. 
  - ​All the fields will be sent as a parameter on the configured URL. ​

### Parameters

- **keyword**:  valid keyword. Means that the keyword sent by the recipient matches with a keyword configured on the current campaign.
- **date:**  ​date of the answer.   YYYY-MM-DD hh:mm:ss
- **timezone:** identifies that the date time is in UTC
- **campaign_id:** the current campaign Identifier that is set for the correspondent campaign of the event of Mo notification.
- **msisdn:**  ​the original recipient number.  
- **customer_id:**  the unique message identifier provided by the customer when sending the message  
- **first_name:** the name of the receipt owner.
- **last_name:** the last name of the receipt owner.
- **notification_type:** the action related to the notification type. It will be: mo_notify for MO answers.


### Example


[https://customerdomain.com?keyword=XXX&date=YYYY-MM-DD%20hh%3Amm%3Ass&campaign_id=xxxx&msisdn=3333333333&first_name=XXX&last_name=XXX&notification_type=mo_notify](https://customerdomain.com?keyword=XXX&date=YYYY-MM-DD%20hh%3Amm%3Ass&campaign_id=xxxx&msisdn=3333333333&first_name=XXX&last_name=XXX&notification_type=mo_notify)

## Receiving EVENTS ​Notifications​
​​Every answer from ​a recipient, it will forward it ​to this ​URL​ set on the campaign​.
Events can be:

- Delivery status notification is the final state of the message received from the carrier 
- Click on an internal landing page link that was sent on the SMS.
- Click on the button inside the internal landing page.
- Click on an external landing page link that was sent on the SMS.

- We highly recommend that to receive ​events notifications the customers should ​insert an HTTPS URL​ on the field ​**URL EVENTS notification.**
 
- Request will be done using the​ **Parametrized​ POST** method​. 
​- All the fields we be sent as a parameter on the configured URL. ​


### Parameters

- **date:**  ​date of the answer.   YYYY-MM-DD hh:mm:ss
- **campaign_id:** the current campaign Identifier that is set for the correspondent campaign of the event of Mo notification. 
- **msisdn:**  ​the original recipient number. 
- **customer_id:**  the unique message identifier provided by the customer when sending the message.
- **first_name:** the name of the receipt owner.
- **last_name:** the last name of the receipt owner.
- **landing_id:** the id generated when the landing page is configured
- **redirect_id:** link of external landing page configured on the campaign.
- **notification_type:**  can be sent one the actions below:
  - **confirmation:** it means that the user clicks on the button inside the Landing Page
  - **view:** it means that the user clicks on the link that redirects to the Landing Page
  - **delivered_sms:** it means that message has been delivered to the destination receipt.
  - **error_sms:** it means that was not possible to deliver the SMS to the receipt
  - **call_notification:** it means that MO API notification was called.


### Example:

[https://customerdomain.com?&date=YYYY-MM-DD%20hh%3Amm%3Ass&campaign_id=xxxx&msisdn=3333333333&first_name=XXX&last_name=XXX&landing_id=XXXX&notification_type=action](https://customerdomain.com?&date=YYYY-MM-DD%20hh%3Amm%3Ass&campaign_id=xxxx&msisdn=3333333333&first_name=XXX&last_name=XXX&landing_id=XXXX&notification_type=action)

