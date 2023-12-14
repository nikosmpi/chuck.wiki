### Documentation for `Chuck` PHP Class

#### Overview
The `Chuck` class in the "chuck.php" file is designed for text manipulation, specifically for converting Greek text to its phonetic equivalent in Latin characters, known as "Greeklish".

#### Method: `greeklish($text)`
- **Purpose:** Converts Greek characters in a given string to their corresponding "Greeklish" representations.
- **Parameters:** 
  - `$text` (string): The Greek text to be converted.
- **Returns:** A string where the Greek characters have been replaced with their "Greeklish" equivalents.

#### Usage Example
```php
include 'chuck.php';

// Sample Greek text
$greek_text = 'Κάποιο ελληνικό κείμενο';

// Convert to Greeklish
$greeklish_text = Chuck::greeklish($greek_text);

echo $greeklish_text; // Outputs the converted text
```

#### Method: `get_svg($filename)`
   - **Purpose:** Loads and returns SVG files from the resource directory.
   - **Parameters:** 
     - `$filename` (string): The name of the SVG file.
   - **Returns:** The content of the SVG file.

#### Method: `svg($filename)`
   - **Purpose:** Prints the content of an SVG file.
   - **Parameters:** 
     - `$filename` (string): The name of the SVG file.

#### Method: `get_esc_email($email)`
   - **Purpose:** Returns a sanitized and escaped email if it is valid.
   - **Parameters:** 
     - `$email` (string): The email to be processed.
   - **Returns:** A sanitized and escaped email, or empty string if the email is not valid.

#### Method: `esc_email($email)`
   - **Purpose:** Prints a sanitized and escaped email.
   - **Parameters:** 
     - `$email` (string): The email to be processed.
