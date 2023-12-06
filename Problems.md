# Build

## pipenv
### install stuck
```[bash]
pipenv install –dev 
```
**Solution**: Remove .lock file + restart PC

## Docker
### VSCode 
Terminal can't run docker image (especially windows)
* **Solution**: workaround with git bash or with ubuntu 

## Testing

### Reuse
don't analyze a certain part of the code with reuse
**Solution**:
```[bash]
# REUSE-IgnoreStart
  _CODE_
# REUSE-IgnoreEnd
```

### Failed checks
1. Go to the specific pull request or Actions [Actions](https://github.com/amosproj/amos2023ws06-sales-lead-qualifier/actions)
2. Click "show all checks"
3. Click "details"
4. Click on the elements with the "red marks"


# BDC
## Google Places API
Language is adjusted to the location from which the API is run
* **Solution**: adjust the language feature, documentation in [Google Solution](https://developers.google.com/places/web-service/search#FindPlaceRequests)

Google search results are based on the location from which the API is run
* **Solution**: Pass a fixed point in the center of the country / city / area of the company (OSMNX) as a location bias, documentation in 
[Google Solution](https://developers.google.com/places/web-service/search#FindPlaceRequests)

# Branch-Management
## Divergent branch
Description: Commits on local and remote are not the same
* **Solution**:
    1. Pull remote changes
    2. Rebase the changes
    3. Solve any conflict during any commit you get from remote

