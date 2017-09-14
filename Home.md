## Example
    <?php
    // Debug
    ini_set('display_errors', 1);
    
    // Configuration: Set file to include
    // Direct
    $phpFile = 'vendor/adibaba/zotero-api-client/src/ZoteroApiCurlRequest.php';
    // Composer autoload
    // $phpFile = __DIR__ . '/vendor/autoload.php';
    
    // Configuration: Set Zotero Api key
    // Set it here: https://www.zotero.org/settings/keys
    $zoteroApiKey = '';
    
    // Configuration: Your user ID for use in API calls
    // Find it here: https://www.zotero.org/settings/keys
    $userID = '';
    
    // Include PHP file
    require_once $phpFile;
    
    // New instance of class
    $request = new Adibaba\ZoteroApiClient\ZoteroApiCurlRequest();
    
    // Set Zotero Api method
    // Method overview: https://www.zotero.org/support/dev/web_api/v3/basics
    $method = '/users/' . $userID . '/items?limit=2';
    
    // Execute request
    $response = $request->setZoteroApiKey($zoteroApiKey)
        ->initialize($method)
        ->execute();
    
    // Check for cURL errors
    if ($response === false) {
        die('cURL error: ' . curl_error($request->getCurlHandle()));
    }
    
    // Print the results
    echo '<!DOCTYPE html><head><title>Zotero API Client</title></head><body><pre>';
    print_r($request->getResponseHeader());
    print_r($response);
    echo '</pre></body></html>';
    ?>