
# Harun Reşid Ergen

## Important Issues and Pull Requests
* Research an API for the Practice App.  
_Issue_ [_#154_](https://github.com/bounswe/bounswe2023group1/issues/154)

* Integrate API with Spring Boot.  
_Issue_ [_#155_](https://github.com/bounswe/bounswe2023group1/issues/155) _Pull Requests_ [_#165_](https://github.com/bounswe/bounswe2023group1/pull/165), [_#167_](https://github.com/bounswe/bounswe2023group1/pull/167), [_#168_](https://github.com/bounswe/bounswe2023group1/pull/168)

* Develop Frontend for Google Geocoding API Page.  
_Issue_ [_#156_](https://github.com/bounswe/bounswe2023group1/issues/156) _Pull Requests_ [_#165_](https://github.com/bounswe/bounswe2023group1/pull/165), [_#167_](https://github.com/bounswe/bounswe2023group1/pull/167)

* Add Practice Application Deliverables to Wiki.  
_Issue_ [_#216_](https://github.com/bounswe/bounswe2023group1/issues/216) 

* Write a POST method for Geocoding API.  
_Issue_ [_#222_](https://github.com/bounswe/bounswe2023group1/issues/222) _Pull Requests_ [_#223_](https://github.com/bounswe/bounswe2023group1/pull/223)

* Write Unit Tests for GeocodeController  
_Issue_ [_#231_](https://github.com/bounswe/bounswe2023group1/issues/231) _Pull Requests_ [_#228_](https://github.com/bounswe/bounswe2023group1/pull/228)



## Utilized Third Party URI
Google Geocoding API, https://developers.google.com/maps/documentation/geocoding/overview

The Geocoding API is a powerful service that allows you to convert addresses into geographic coordinates (latitude and longitude) and vice versa. It enables you to retrieve precise location data, such as the street address, city, state, country, postal code, and more.

With the Geocoding API, you can send an HTTP request and receive the geolocation information in either JSON or XML format. This API provides flexible geocoding capabilities, allowing you to perform various tasks, including geocoding addresses, reverse geocoding (converting coordinates into an address), and batch geocoding for processing multiple addresses simultaneously.

## API Endpoints
* GET /geocode: This endpoint accepts a "address" parameter in the request and returns the geolocation data (latitude, longitude, and address) for the provided address. If successful, the API responds with a JSON object containing the geolocation information. In case of any errors, appropriate error messages are returned.

* GET /reverse_geocode: This endpoint takes "latitude" and "longitude" parameters in the request and performs reverse geocoding to obtain the corresponding address for the given coordinates. Similar to the /geocode endpoint, it returns a JSON object with the address details if the reverse geocoding is successful. Otherwise, it provides error messages indicating the failure.

* POST /geocode: This endpoint allows users to save geocode data by sending a POST request with a JSON payload containing the geocode data. The geocode data is then processed and saved by the GeocodeService. Upon successful saving, the API responds with a success message. If there are any errors during the saving process, appropriate error messages are returned.

## Unit Tests
GET request to the /geocode endpoint with the address parameter set to "New York", and verifies that the response contains the expected latitude, longitude, and address values. 
```java
@Test
    public void testGeocode() throws Exception {
        when(geocodeService.geocodeAddress("New York")).thenReturn(geocodeData);

        mockMvc.perform(get("/geocode")
                .param("address", "New York"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("latitude").value(40.7128))
                .andExpect(jsonPath("longitude").value(-74.0060))
                .andExpect(jsonPath("address").value("New York"));
    }
```

GET request to the /reverse_geocode endpoint with the latitude and longitude parameters set to 40.7128 and -74.0060 respectively, and verifies that the response contains the expected latitude, longitude, and address values.
```java
@Test
    public void testReverseGeocode() throws Exception {
        when(geocodeService.reverseGeocodeCoordinates(40.7128, -74.0060)).thenReturn(geocodeData);

        mockMvc.perform(get("/reverse_geocode")
                .param("latitude", "40.7128")
                .param("longitude", "-74.0060"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("latitude").value(40.7128))
                .andExpect(jsonPath("longitude").value(-74.0060))
                .andExpect(jsonPath("address").value("New York"));
    }
```

POST request to the /geocode endpoint with a JSON payload representing geocode data, and verifies that the response contains the expected success message. It helps ensure that the saving functionality of the GeocodeController is working correctly.
```java
@Test
    public void testSaveGeocodeData() throws Exception {
        when(geocodeService.saveGeocodeData(any(GeocodeData.class))).thenReturn(geocodeData);

        mockMvc.perform(post("/geocode")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"latitude\":40.7128,\"longitude\":-74.0060,\"address\":\"New York\"}"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("message").value("Geocode data saved successfully"));
    }
```

## Sample Calls
### Sample Request: 1
Request: GET http://localhost:4000/geocode?address="1600%20Amphitheatre%20Parkway,%20Mountain%20View,%20CA"

JSON:  
![json1](https://github.com/bounswe/bounswe2023group1/assets/83069560/7684bcd3-3efa-43b1-8106-fdb73822dda3)

Header:  
![header1](https://github.com/bounswe/bounswe2023group1/assets/83069560/2008c80f-23d4-4e1e-8358-d44818d5b2fd)


### Sample Request: 2

Request: GET http://localhost:4000/reverse_geocode?latitude=40.23&longitude=37.25

JSON:\
![json2](https://github.com/bounswe/bounswe2023group1/assets/83069560/c24e8029-b141-457b-b49a-9cd94897d502)

Header:\
![header2](https://github.com/bounswe/bounswe2023group1/assets/83069560/9d8a6543-37c4-42c1-889e-f70a5509b607)

## Challenges
During the implementation, I faced several challenges. Since I was new to frameworks like Spring Boot and version control systems like Git, there was a learning curve involved. Understanding the framework's architecture and conventions took some time. Collaborating with my team members on the codebase sometimes led to merge conflicts, which required careful resolution. Debugging and troubleshooting issues also required my attention to detail. Balancing the learning process with project deadlines was a challenge, but I remained determined and committed to learning. Despite these challenges, I was able to overcome them and make significant contributions to the project.
