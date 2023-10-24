# Embed Fit Hub API

You can place the Fit Hub API on your web page or within your app as a simple iframe. Below are some tips to achieve it in your library of choice.

## Web

Use a simple HTTP request. Set the Fit Hub API URL as the src attribute of an iframe.

```
<iframe
  width="375"
  height="812"
  style="border:0"
  loading="lazy"
  src="https://chat-6f260.web.app/corporation?token=AUTHENTICATION_TOKEN">
</iframe>
```

### React

A simple app example to add Fit Hub to your react app:

```
function App() {
  return (
    <div className="App">
      <h3>Fit Hub in React</h3>
      <iframe src="https://chat-6f260.web.app/corporation?token=AUTHENTICATION_TOKEN" width={375} height={812}></iframe>
    </div>
  );
}

export default App;
```

## Mobile Apps

Below are examples to embed the API in some of the popular mobile app libraries.

### Flutter

Use the `WebView` widget to include an iframe in a Flutter mobile or web app. WebView allows you to interact with the site content using native code and have greater control over how it is displayed and organized.

[https://pub.dev/packages/webview_flutter](https://pub.dev/packages/webview_flutter)

Steps to add the WebView widget in your project.

1. First import the package

`import 'package:webview_flutter/webview_flutter.dart';`

2. Then create the webViewController and give the Fit Hub API URL in the WebView.

`final webViewController = WebViewController()
    ..loadRequest(Uri.parse("https://chat-6f260.web.app/corporation?token=AUTHENTICATION_TOKEN"));`

3. A simple example to add Fit Hub in the WebView in a Flutter Application.

```
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';

void main() {
  runApp(const MaterialApp(home: MyApp()));
}

class MyApp extends StatefulWidget {
  const MyApp({super.key});

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  final webViewController = WebViewController()
    ..loadRequest(Uri.parse("https://chat-6f260.web.app/corporation?token=AUTHENTICATION_TOKEN"));

  @override
  Widget build(BuildContext context) {
    return Scaffold(
        appBar: AppBar(
          title: const Text("Fit Hub WebView"),
        ),
        body: WebViewWidget(controller: webViewController));
  }
}
```

That's how easy it is to add Fit Hub like an iFrame inside your Flutter application. The WebView plugin automatically uses the Android WebView in case of Android applications and WKWebView in case of iOS applications.

### React Native

Similarly React Native provides a web view component.

1. Install the react-native-webview component,

`npm install --save react-native-webview`

2. Once you install the component in your project, you can use it as shown below,

```
import { WebView } from 'react-native-webview'; 

class MyInlineFitHubWeb extends Component { 
  render() { 
    return ( 
      <WebView 
        originWhitelist={['*']} 
        source={{ html: "<iFrame src='https://chat-6f260.web.app/corporation?token=AUTHENTICATION_TOKEN' />" }} /> 
    ); 
  } 
}
```