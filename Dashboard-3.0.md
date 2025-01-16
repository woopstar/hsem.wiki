# Working Mode Recommendation

## Requirements
* Apexchart
* HSEM version 3.0.0-beta2 or later.

## Preview
<img width="940" alt="image" src="https://github.com/user-attachments/assets/751a07aa-c4b1-48a0-a9f9-a297497546a4" />

## Apexchart code
```yaml
type: custom:apexcharts-card
experimental:
  disable_config_validation: true
grid_options:
  columns: full
layout_options:
  grid_columns: 3
  grid_rows: 1
header:
  show: false
  title: Recommendations
graph_span: 23h
span:
  start: day
now:
  show: true
  color: red
  label: Now
apex_config:
  chart:
    height: 120
  xaxis:
    labels:
      format: HH
      rotate: -90
      rotateAlways: true
      hideOverlappingLabels: false
      style:
        fontSize: 10
        font weight: 10
  yaxis:
    show: false
    min: 0
    max: 1
    tickAmount: 1
series:
  - name: Time of Use Luna2000
    entity: sensor.hsem_workingmode_sensor
    attribute: hourly_calculations
    type: area
    opacity: 1
    show:
      legend_value: false
    data_generator: >
      return Object.keys(entity.attributes.hourly_calculations).flatMap(hour =>
      {
        const [s, e] = hour.split('-');
        const startTimestamp = new Date(new Date().setHours(s, 0, 0, 0)).getTime();
        const endTimestamp = new Date(new Date().setHours(s, 59, 59, 0)).getTime();
        const value = entity.attributes.hourly_calculations[hour].recommendation === 'time_of_use_luna2000' ? 1 : null
        return [
          [startTimestamp, value],
          [endTimestamp, value]
        ];
      });
    color: "#8b5cf6"
  - name: Maximise Self Consumption
    entity: sensor.hsem_workingmode_sensor
    attribute: hourly_calculations
    type: area
    opacity: 1
    show:
      legend_value: false
    data_generator: >
      return Object.keys(entity.attributes.hourly_calculations).flatMap(hour =>
      {
        const [s, e] = hour.split('-');
        const startTimestamp = new Date(new Date().setHours(s, 0, 0, 0)).getTime();
        const endTimestamp = new Date(new Date().setHours(s, 59, 59, 0)).getTime();
        const value = entity.attributes.hourly_calculations[hour].recommendation === 'maximise_self_consumption' ? 1 : null
        return [
          [startTimestamp, value],
          [endTimestamp, value]
        ];
      });
    color: "#22c55e"
  - name: Batteries Charge From Grid
    entity: sensor.hsem_workingmode_sensor
    attribute: hourly_calculations
    type: area
    opacity: 1
    show:
      legend_value: false
    data_generator: >
      return Object.keys(entity.attributes.hourly_calculations).flatMap(hour =>
      {
        const [s, e] = hour.split('-');
        const startTimestamp = new Date(new Date().setHours(s, 0, 0, 0)).getTime();
        const endTimestamp = new Date(new Date().setHours(s, 59, 59, 0)).getTime();
        const value = entity.attributes.hourly_calculations[hour].recommendation === 'batteries_charge_grid' ? 1 : null
        return [
          [startTimestamp, value],
          [endTimestamp, value]
        ];
      });
    color: "#ef4444"
  - name: Batteries Charge From Solar
    entity: sensor.hsem_workingmode_sensor
    attribute: hourly_calculations
    type: area
    opacity: 1
    show:
      legend_value: false
    data_generator: >
      return Object.keys(entity.attributes.hourly_calculations).flatMap(hour =>
      {
        const [s, e] = hour.split('-');
        const startTimestamp = new Date(new Date().setHours(s, 0, 0, 0)).getTime();
        const endTimestamp = new Date(new Date().setHours(s, 59, 59, 0)).getTime();
        const value = entity.attributes.hourly_calculations[hour].recommendation === 'batteries_charge_solar' ? 1 : null
        return [
          [startTimestamp, value],
          [endTimestamp, value]
        ];
      });
    color: "#86efac"
  - name: Batteries Discharge Mode
    entity: sensor.hsem_workingmode_sensor
    attribute: hourly_calculations
    type: area
    opacity: 1
    show:
      legend_value: false
    data_generator: >
      return Object.keys(entity.attributes.hourly_calculations).flatMap(hour =>
      {
        const [s, e] = hour.split('-');
        const startTimestamp = new Date(new Date().setHours(s, 0, 0, 0)).getTime();
        const endTimestamp = new Date(new Date().setHours(s, 59, 59, 0)).getTime();
        const value = entity.attributes.hourly_calculations[hour].recommendation === 'batteries_discharge_mode' ? 1 : null
        return [
          [startTimestamp, value],
          [endTimestamp, value]
        ];
      });
    color: orange
  - name: Batteries Wait Mode
    entity: sensor.hsem_workingmode_sensor
    attribute: hourly_calculations
    type: area
    opacity: 1
    show:
      legend_value: false
    data_generator: >
      return Object.keys(entity.attributes.hourly_calculations).flatMap(hour =>
      {
        const [s, e] = hour.split('-');
        const startTimestamp = new Date(new Date().setHours(s, 0, 0, 0)).getTime();
        const endTimestamp = new Date(new Date().setHours(s, 59, 59, 0)).getTime();
        const value = entity.attributes.hourly_calculations[hour].recommendation === 'batteries_wait_mode' ? 1 : null
        return [
          [startTimestamp, value],
          [endTimestamp, value]
        ];
      });
    color: blue
```