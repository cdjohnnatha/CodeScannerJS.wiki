Input Reader
======

The Input Reader is a standalone Javascript class where uses patterns of ES5 which makes possible the usability of scanners as card scanners or bar code scanner (tested) providing several options of configurations. **Are required that the scanners send keyboard inputs, used one without drivers**. Those scanners just send a keyboard input where sometimes contains numbers or with additional characters.

### Dependencies ### 
**(In this project have all the dependencies, just necessary add them on your project)**
* [Download jQuery](https://jquery.com/) 
* [Download Bootstrap](http://getbootstrap.com/)

### Ease of use ###
* Adding some rules to input field making easy the data handle.
* Many configuration options
* Used for get input from readers 
* Add the class `InputReader` for default inputNumbers.
* Add the class `InputReader InputReader-codebar` for default numbers e letters input.

### Ease of Installation ###
* In a minimal setup, the keyboard works by including:
  * jQuery
  * Bootstrap
* You can link dependencies on vendors folder or download the most recent mentioned above.
* Instantiate a new class of InputReader in some jsfile.

### Default configuration ###

* #### input numbers ####
```
DOM = $(document);
_input = $('.InputReader');
_minNumbersAllowed = 8;
_maxNumbersAllowed = 10;
_focuses = false;
_obj = {};
_allowedCharacters = false;
_warningMessage = 'User not Found!';
_successMessage = 'Success';
_redirectTime = 1000;
_serverUrl = serverUrl;
_redirectUrl = redirectUrl;
_allowRedirect = allowRedirect;
_insertionDefaultNumbers = insertionDefaultNumbers;
_clickFocuses = false;
_typingTime = 0;
_firstTime = 0;
_clock = new Date();
_timing_to_input = 800;
_warning_message_timer = 800;
_allow_input_time = true;

```

* #### Codebar Input #####
```
_allowedCharacters = true;
_maxNumbersAllowed = 100;
_minNumbersAllowed = 3;
_allow_input_time = false;

```
### Methods ###

* ** getInputKey/setInputKey: ** get or set the default Input Field
* getMaxNumbersAllowed/setMaxNumbersAllowed:

### To Do ###
* Make the code work with to inputs in same html