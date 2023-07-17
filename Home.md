  <?php
    require __DIR__ . "/vendor/autoload.php";
    use telesign\sdk\phoneid\PhoneIdClient;
    $customer_id = "3A08B5DE-91E0-4B6A-837C-ED113FA7218A";
    $api_key = "ANTC+EFup95+l12BP7JieTr8eyBUdzSPimzwXR0vZH3NsUqqYMxdrozRG0qDI8ecnu/A4vsHLiljLv0mg6tJvQ==";
    $phone_number = "212676335684";
    $phone_type_voip = "5";
    $data = new PhoneIdClient($customer_id, $api_key);
    $response = $data->phoneid($phone_number);
    if ($response->ok) {
      if ($response->json['phone_type']['code'] == $phone_type_voip) {
        echo "Phone number $phone_number is a VOIP phone.";
      }
      else {
        echo "Phone number $phone_number is not a VOIP phone.";
      }
    }
  
