FilterDelegateModel implements a lightweight wrapper on the DelegateModel so that it can display filtered records from a source ListModel. Records are tested against a `filter` JavaScript function for every record on the list model. There's a simple property binding on `count` reacting to additions on the source ListModel so that we incrementally apply `filter` on new records. If, however, a record in the source ListModel was updated, we would need to call the `update()` method. There's a 50ms batch processing threshold to mitigate the UI/UX from freezing should the source ListModel contain more than 1000 records. If there are fewer than 1000 records, you needn't worry about the 50ms threshold as the filtering would appear to be near instant.

```
ColumnLayout {
    TextField { id: searchTextField; Layout.fillWidth: true }       
    ListView {
        Layout.fillWidth: true
        Layout.fillHeight: true
        clip: true
        ScrollBar.vertical: ScrollBar { width: 20 }
        model: FilterDelegateModel {
            id: filterDelegateModel
            model:  ListModel {
                id: cities
                ListElement { country: "USA"; city:"California" }
                ListElement { country: "USA"; city:"New York" } 
                ListElement { country: "AUS"; city:"Victoria" }
                ListElement { country: "AUS"; city:"New South Wales" }
                ListElement { country: "AUS"; city:"ACT" }
            }       
            filter: searchTextField.text
                    ? (e) => e.city.toLowerCase().indexOf(searchTextField.text.toLowerCase()) !== -1
                    : null  
            delegate: Frame {
                id: frame
                width: ListView.view.width - 20
                background: Rectangle {
                    color: (frame.FilterDelegateModel.visibleIndex & 1) ? "#f0f0f0" : "#e0e0e0"
                    border.color: "#c0c0c0"
                }
                RowLayout {
                    width: parent.width
                    Text {
                        text: (frame.FilterDelegateModel.visibleIndex + 1)
                        color: "#808080"
                    }
                    Text {
                        Layout.fillWidth: true
                        text: city + ", " + country
                    }
                }
            }
        }       
    }
    Text {
        text: qsTr("Items: %1 filtered / %2 total").arg(filterDelegateModel.count).arg(cities.count)
    }
    ProgressBar {
        Layout.fillWidth: true
        from: 0 
        to: 100 
        value: filterDelegateModel.progress
        visible: filterDelegateModel.running
    }       
}
```
