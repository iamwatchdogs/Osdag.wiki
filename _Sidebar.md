# gvbfdv


```py
for col, (key, value) in enumerate(selectable_options.items()):
  combo_box_list = []
  for row in range(8):
    combo_box = QtWidgets.QComboBox()
    if key == 'Connection Location':
      value = selectable_options['Connection Location']["Angle']
    combo_box.addItems(value)
    table_widget.setCellWidget(row, col, combo_box)
    combo_box_list.append(combo_box)
  combo_box_dictionary[key] = combo_box_list

for index, secpro_QComboBox in enumerate(combo_box_dictionary['Section profile']):
  connloc_QComboBox = combo_box_dictionary['Connection Location'][index]
  secpro_QComboBox.activated.connect(
    connloc_QComboBox.clear() or
    connloc_QComboBox.addItems(
      selectable_options['Connection Location'][ 'Angle' if secpro_QComboBox.currentText() in ['Angle', 'Star Angles', 'Back to Back Angles'] else 'Channel']
    )
  )
```

```py
        for col, (key, value) in enumerate(selectable_options.items()):
                    combo_box_list = []
                    for row in range(8):
                        combo_box = QtWidgets.QComboBox()
                        if key == 'Connection Location':
                            value = selectable_options['Connection Location']['Angle']
                        combo_box.addItems(value)
                        table_widget.setCellWidget(row, col, combo_box)
                        combo_box_list.append(combo_box)
                    combo_box_dictionary[key] = combo_box_list

                for index, secpro_QComboBox in enumerate(combo_box_dictionary['Section profile']):
                    connloc_QComboBox = combo_box_dictionary['Connection Location'][index]
                    secpro_QComboBox.activated.connect(
                        connloc_QComboBox.clear() or
                        connloc_QComboBox.addItems(
                            selectable_options['Connection Location']['Angle' if secpro_QComboBox.currentText() in ['Angle', 'Star Angles', 'Back to Back Angles'] else 'Channel']
                        )
                    )
```