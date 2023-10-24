# Embed Fit Hub API

You can place the Fit Hub API on your web page or within your app as a simple iframe. Below are some tips to achieve it in your library of choice.

## Web

Use a simple HTTP request; no JavaScript. Set the Fit Hub API URL as the src attribute of an iframe.

```
<iframe
  width="375"
  height="812"
  style="border:0"
  loading="lazy"
  allowfullscreen
  referrerpolicy="no-referrer-when-downgrade"
  src="https://chat-6f260.web.app/corporation?token=AUTHENTICATION_TOKEN">
</iframe>
```

## Flutter

Use the `WebView` widget to include an iframe in a Flutter mobile or web app.

[href](https://pub.dev/packages/webview_flutter)https://pub.dev/packages/webview_flutter

## React Native