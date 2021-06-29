# API Documentation / Backend Routes

## Kits
* ```POST /api/kits```
    * Creates a new kit
* ```GET /api/kits```
    * Gets kits
* ```DELETE /api/kits/:id```
    * Deletes a kit
* ```PUT /api/kits/:id```
    * Edits a kit

## Samples
* ```GET /api/samples```
    * Gets drum samples 
* ```DELETE /api/kits/samples/:id```
    * Deletes a drum sample from a kit
* ```PUT /api/kits/samples/:id```
    * Edits a drum sample on a given kit
    
## Reviews
* ```POST /api/reviews/kits/:id```
    * Creates a review of a kit
* ```GET /api/reviews/kits/:id```
    * Gets reviews for a given kit
* ```PUT /api/reviews/:id```
    * Edits a review on a kit
* ```DELETE /api/reviews/:id```
    * Deletes a review