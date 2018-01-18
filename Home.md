# Demo I: Bitcoin Price in Real Time—an Implementation of the HTML 5 WebSocket Interface 
## A Demo with a <em font-size="14" style= "color:#ff6666;"><b>WebSocket!</b></em>" :blush:
##### Beta Version 1.0
###### This document was first issued on November 1, 2017.
 
## Welcome to the Wiki!
The sections that follow describe the demo files, functionality, and known issues.

## Files

The *js-client-socket.js* file contains the JavaScript client.
The CSS folder contains the Cascading Style Sheets, level 2 (CSS2) file.

### Required Scripts
The client requires the following scripts to run:

* highcharts.js: The client uses the  [Highcharts API]('https://www.highcharts.com/') to
    create the chart on the Web page of the demo.

* jquery-3.2.1.js: The client uses the JQuery *ready* event to begin script execution.

These scripts are included in the *index.html* file.

## Functionality

 The JavaScript client in Demo I gets real-time bitcoin price updates from a Bitfinex WebSocket server and 
 displays the prices in a chart, as shown in the following graphic:<br><br>
![](http://www.advancedtechnicalwriter.com/web-page-price-update-small.png)

## Known Issues -- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) 

 ### ID 1 - Insufficient Testing with Browsers for the iOS, Windows Mobile, and Android Platforms          
 
 #### Increment 1 - Ending November 1, 2017
 The JavaScript client in the demo was not tested with all browsers that run on mobile platforms. 
  #### Increment 2 - Ending December 15, 2017![New!](new.jpg "Yippy!")
 **The client was tested in the Responsive Design Mode of Firefox.** 
 I added Media queries to the CSS file to make the client more adaptive to small devices in the range of
 320-768 pixels in width. In the next 
 program increment, I will test the client using a simulator or emulator for mobile devices. Then, I will test the   client on actual mobile devices.<br><br>
 **Retrospective Takeaway:** I should have first designed the client Web page for the smallest mobile device. Then increased the min-width property  in the CSS file to include larger devices.<br>
 