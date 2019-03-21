# Importing ListItem 
ListItem is an element from React Native Elements. To import, place this at the top of your screen file. 
`import { ListItem } from 'react-native-elements';`
# Implementing using FlatList (No Checkboxes or Chevrons)
To implement using FlatList.
```
keyExtractor = (item, index) => index.toString();
renderItem = ({ item }) => (
  <ListItem
    title={item.yourtitle}
  />
)
  render() {
    return (
      <FlatList
      keyExtractor = {this.keyExtractor}
      data={your_data}
      renderItem={this.renderItem}
      />
    );
  }
```

# Implementing ListItem using FlatList with Checkboxes and Chevron
```
state = { checked: [], }

press = item => {
    console.log("This was pressed");
    const { checked } = this.state;
    if (!checked.includes(item)) {
      this.setState({ checked: [...checked, item] });
  } else {
    this.setState({ checked: checked.filter(a => a !== item) });
  }
};

keyExtractor = (item, index) => index.toString();
renderItem = ({ item }) => (
  <ListItem
      checkBox= {{
      checkedIcon: 'circle',
      uncheckedIcon: 'circle',
      checkedColor:'#B6BF00',
      uncheckedColor: '#B6BF80',
      center: true,
      onPress: () => this.press(item),
      checked: this.state.checked.includes(item),
    }}
    title={item.name}
    chevron={true}
  />
)
  render() {
    return (
      <FlatList
      keyExtractor = {this.keyExtractor}
      data={your_data}
      extraData={this.state}
      renderItem={this.renderItem}
      />
    );
  }


