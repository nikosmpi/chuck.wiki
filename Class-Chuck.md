### Documentation for `Chuck` PHP Class

#### Overview
The `Chuck` class in the "chuck.php" file is designed for text manipulation, specifically for converting Greek text to its phonetic equivalent in Latin characters, known as "Greeklish".

#### Method: `greeklish($text)`
- **Purpose:** Converts Greek characters in a given string to their corresponding "Greeklish" representations.
- **Parameters:** 
  - `$text` (string): The Greek text to be converted.
- **Returns:** A string where the Greek characters have been replaced with their "Greeklish" equivalents.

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

#### Method: `integer_to_roman($integer)`
   - **Purpose:** Converts an integer to its Roman numeral representation.
   - **Parameters:**
     - `$integer` (int): The integer to be converted.
   - **Returns:** A string representing the Roman numeral equivalent of the given integer.

#### Method: `greek_month($m)`
   - **Purpose:** Converts a numeric month to its Greek name equivalent.
   - **Parameters:**
     - `$m` (int): The numeric representation of the month (0-11).
   - **Returns:** The Greek name of the month.

#### Method: `greek_day($d)`
   - **Purpose:** Converts a numeric day of the week to its Greek name equivalent.
   - **Parameters:**
     - `$d` (int): The numeric representation of the day of the week (0-6, where 0 represents Monday).
   - **Returns:** The Greek name of the day.

#### Method: `greek_date($date)`
   - **Purpose:** Formats a given date into a Greek date string.
   - **Parameters:**
     - `$date` (string): The date in a format that can be understood by PHP's `strtotime()` function.
   - **Returns:** A string representing the formatted date in Greek.

#### Method: `time($time)`
   - **Purpose:** Formats a time string by removing seconds.
   - **Parameters:**
     - `$time` (string): The time in 'HH:MM:SS' format.
   - **Returns:** The time in 'HH:MM' format, or the original string if formatting is not possible.

#### Method: `get_esc_tel($tel)`
   - **Purpose:** Sanitizes and escapes a telephone number.
   - **Parameters:**
     - `$tel` (string): The telephone number to be processed.
   - **Returns:** A sanitized and escaped telephone number. If the number is not valid, it returns an empty string.

#### Method: `esc_tel($tel)`
   - **Purpose:** Prints a sanitized and escaped telephone number.
   - **Parameters:**
     - `$tel` (string): The telephone number to be processed.

#### Method: `get_upper($text)`
   - **Purpose:** Converts a given string to uppercase.
   - **Parameters:**
     - `$text` (string): The text to be converted.
   - **Returns:** The given string converted to uppercase.

#### Method: `upper($text)`
   - **Purpose:** Prints the given string in uppercase.
   - **Parameters:**
      - `$text` (string): The text to be converted.

#### Method: `get_sc_element($element, $attributes = [])`
   - **Purpose:** Retrieves a shortcode element with specified attributes.
   - **Parameters:**
      - `$element` (string): The name of the shortcode element.
      - `$attributes` (array): An associative array of attributes for the element. (Optional)
   - **Returns:** A string representing the rendered shortcode element with the specified attributes.

#### Method: `sc_element($element, $attributes = [])`
   - **Purpose:** Prints a shortcode element with specified attributes.
   - **Parameters:**
      - `$element` (string): The name of the shortcode element.
      - `$attributes` (array): An associative array of attributes for the element. (Optional)

#### Method: `get_element($element, $attributes = [], $content = '')`
   - **Purpose:** Retrieves an HTML element with specified attributes and content.
   - **Parameters:**
      - `$element` (string): The tag name of the HTML element.
      - `$attributes` (array): An associative array of attributes for the element. (Optional)
      - `$content` (string): The content to be enclosed within the element. (Optional)
   - **Returns:** A string representing the HTML element with the specified attributes and content.

#### Method: `element($element, $attributes = [], $content = '')`
   - **Purpose:** Prints an HTML element with specified attributes and content.
   - **Parameters:**
      - `$element` (string): The tag name of the HTML element.
      - `$attributes` (array): An associative array of attributes for the element. (Optional)
      - `$content` (string): The content to be enclosed within the element. (Optional)

#### Method: `get_lazy($image_id, $size = 'thumbnail', $attr = '')`
   - **Purpose:** Retrieves a lazy-loaded image with specified size and attributes.
   - **Parameters:**
      - `$image_id` (int|string): The ID or path of the image.
      - `$size` (string): The size of the image (e.g., 'thumbnail', 'medium', 'large'). Default is 'thumbnail'.
      - `$attr` (string|array): Additional attributes for the image tag. (Optional)
   - **Returns:** A string representing an HTML `img` element with lazy-loading attributes.

#### Method: `lazy($image_id, $size = 'thumbnail', $attr = '')`
   - **Purpose:** Prints a lazy-loaded image with specified size and attributes.
   - **Parameters:**
      - `$image_id` (int|string): The ID or path of the image.
      - `$size` (string): The size of the image (e.g., 'thumbnail', 'medium', 'large'). Default is 'thumbnail'.
      - `$attr` (string|array): Additional attributes for the image tag. (Optional)

#### Method: `get_image($image_id, $size = 'thumbnail', $attr = '')`
   - **Purpose:** Retrieves an image with specified size and attributes.
   - **Parameters:**
      - `$image_id` (int|string): The ID or path of the image.
      - `$size` (string): The size of the image (e.g., 'thumbnail', 'medium', 'large'). Default is 'thumbnail'.
      - `$attr` (string|array): Additional attributes for the image tag. (Optional)
   - **Returns:** A string representing an HTML `img` element.

#### Method: `image($image_id, $size = 'thumbnail', $attr = '')`
   - **Purpose:** Prints an image with specified size and attributes.
   - **Parameters:**
      - `$image_id` (int|string): The ID or path of the image.
      - `$size` (string): The size of the image (e.g., 'thumbnail', 'medium', 'large'). Default is 'thumbnail'.
      - `$attr` (string|array): Additional attributes for the image tag. (Optional)

#### Method: `get_src($image_id, $size = 'thumbnail')`
   - **Purpose:** Retrieves the source URL of an image with a specified size.
   - **Parameters:**
      - `$image_id` (int|string): The ID or path of the image.
      - `$size` (string): The size of the image (e.g., 'thumbnail', 'medium', 'large'). Default is 'thumbnail'.
   - **Returns:** A string representing the source URL of the specified image.

#### Method: `get_img_alt($image_id)`
   - **Purpose:** Retrieves the alternative text (alt text) for an image.
   - **Parameters:**
      - `$image_id` (int|string): The ID or path of the image.
   - **Returns:** A string representing the alt text of the image. If no alt text is found, returns an empty string.

#### Method: `img_alt($image_id)`
   - **Purpose:** Prints the alternative text (alt text) for an image.
   - **Parameters:**
      - `$image_id` (int|string): The ID or path of the image.

#### Method: `get_bem($base, $element = '', $modifiers = [])`
    - **Purpose:** Constructs a BEM (Block Element Modifier) class name string based on provided parameters.
    - **Parameters:**
      - `$base` (string): The base of the BEM class name.
      - `$element` (string): The element part of the BEM class name. (Optional)
      - `$modifiers` (array): An array of modifiers to apply to the BEM class name. (Optional)
    - **Returns:** A string representing the complete BEM class name.

#### Method: `bem($base, $element = '', $modifiers = [])`
    - **Purpose:** Prints a BEM (Block Element Modifier) class name based on provided parameters.
    - **Parameters:**
      - `$base` (string): The base of the BEM class name.
      - `$element` (string): The element part of the BEM class name. (Optional)
      - `$modifiers` (array): An array of modifiers to apply to the BEM class name. (Optional)

#### Method: `time_without_seconds($time)`
    - **Purpose:** Formats a time string to exclude seconds.
    - **Parameters:**
      - `$time` (string): The time in 'HH:MM:SS' format or similar.
    - **Returns:** The time in 'HH:MM' format, or the original string if formatting is not applicable.

#### Method: `date_greek($date, $format)`
    - **Purpose:** Formats a date into a specified format and translates it into Greek.
    - **Parameters:**
      - `$date` (string): The date in a format recognized by PHP's `strtotime()`.
      - `$format` (string): The format to which the date should be converted, following PHP's date format standards.
    - **Returns:** The formatted date in Greek.
