# Frontend Routes

* `/`
  * `HomePage`
  * `PinIndex`
    * `PinIndexItem`
* `/pin-creation-tool`
  * `PinForm`
* `/:username`
  * `UserProfile`
  * `BoardIndex`
    * `BoardIndexItem`
* `/:username/_created`
  * `PinIndex`
    * `PinIndexItem`
* `/:username/_saved`
  * `BoardIndex`
    * `BoardIndexItem`
* `/pins/:pinId`
  * `PinPage`
* `/boards/:boardId`
  * `BoardPage`