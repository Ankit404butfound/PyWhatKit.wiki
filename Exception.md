Custom Exceptions present within PyWhatKit library

* **CountryCodeException** <br>
  This exception is raised when the Phone Number passed as a string to the `sendwhatmsg` and `sendwhatmsg_to_group` function does not contain the country code. The country code is something that starts with + like `+91` is for India and so on. For Example, the Correct form to pass an Indian Phone Number is `+912345678900`.

* **CallTimeException** <br>
  This exception is raised when the time left to send the message is less than the `wait_time` as WhatsApp Web takes some time to open and load to the chat.

* **InternetException** <br>
  This exception is raised when the the host machine is not connected to the Internet.

* **InvalidBrowserName** <br>
  This exception is raised when the `browser` parameter of the `sendwhatmsg()` function does not receive a valid browser name. Valid names are chrome, firefox, brave, opera.
  
* **UnsupportedEmailProvider** <br>
    This exception is raised when the email provider (derived from the email address, see [this](https://github.com/Ankit404butfound/PyWhatKit/wiki/Sending-a-Mail)) is currently not supported by the library. It occurs when the provider can't be found in the hostnames dictionary declared in `mail.py`. 