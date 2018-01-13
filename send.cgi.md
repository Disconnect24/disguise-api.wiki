Example from Wii. The following is a single mail sent to multiple recipients with a Mii.

```
POST /cgi-bin/send.cgi HTTP/1.1
Host: mtw.rc24.xyz
User-Agent: WiiConnect24/2.0.3.1
Content-Type: multipart/form-data; boundary=t9Sf4yfjf1RtvDu3AA
Content-Length: 1160

--t9Sf4yfjf1RtvDu3AA
Content-Disposition: form-data; name="mlid"

mlid=wFRIEND_CODE
passwd=PASSWD
--t9Sf4yfjf1RtvDu3AA
Content-Disposition: form-data; name="m1"

MAIL FROM: etc@rc24.xyz
RCPT TO: etc@rc24.xyz
RCPT TO: etc@rc24.xyz
DATA
Date: 26 Nov 2017 02:22:06 -0000
From: etc@rc24.xyz
To: etc@rc24.xyz,
 etc@rc24.xyz
Message-Id: <000D30001829F1ACFA76B03B235EE@rc24.xyz>
X-Wii-AppId: 2-48414341-0001
X-WiiFace: [redacted]
MIME-Version: 1.0
Content-Type: text/plain; charset=us-ascii
Content-Transfer-Encoding: 7bit


--t9Sf4yfjf1RtvDu3AA--
```
