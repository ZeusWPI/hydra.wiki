# Updating info-content or Associations
Make all changes to the plist files.
Convert plist to json on OSX: `plutil -convert json info-content.plist -o info-content.json`

Pretty print after converting with: `python -mjson.tool`