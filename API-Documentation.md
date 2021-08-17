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
* ```POST /api/samples```
* ```PUT /samples/:id```
    * Edits a drum sample, which will also change it as displayed in its kit
* ```DELETE /samples/:id```
    * Deletes a drum sample from a kit

# **Future Content**
## Reviews
* ```GET /api/reviews/kits/:id```
    * Gets reviews for a given kit
* ```POST /api/reviews/kits/:id```
    * Creates a review of a kit
* ```PUT /api/reviews/:id```
    * Edits a review on a kit
* ```DELETE /api/reviews/:id```
    * Deletes a review

## Favorites
* ```GET /api/favorites/:id```
* ```POST /api/favorites```
* ```PUT /api/favorites/:id```
* ```DELETE /api/favorites/:id```