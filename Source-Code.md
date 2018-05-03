**incidents-add.html**

````
<ion-header>
  <ion-navbar>
    <button ion-button menuToggle>
      <ion-icon name="menu"></ion-icon>
    </button>
    <ion-title>Add Incident</ion-title>
  </ion-navbar>
</ion-header>

<ion-content padding>
  <form (ngSubmit)="onSubmit()">

    <ion-list>

      <ion-item>
        <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Type</ion-label>
        <ion-select [(ngModel)]="inputData.inc_type" [ngModelOptions]="{standalone: true}" required>
          <ion-option value="Reportable Incident">Reportable Incident</ion-option>
          <ion-option value="Non-Reportable Incident">Non-Reportable Incident</ion-option>
          <ion-option value="Property Damage">Property Damage</ion-option>
          <ion-option value="DG Spillage">DG Spillage</ion-option>
        </ion-select>
      </ion-item>

      <ion-item>
        <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Title</ion-label>
        <ion-input [(ngModel)]="inputData.inc_title" [ngModelOptions]="{standalone: true}" required></ion-input>
      </ion-item>

      <ion-item>
        <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Date</ion-label>
        <ion-datetime displayFormat="DD MMM YYYY" pickerFormat="DD MMM YYYY" [(ngModel)]="inputData.inc_time" [ngModelOptions]="{standalone: true}"></ion-datetime>
      </ion-item>
  
      <ion-item>
        <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Time</ion-label>
        <ion-datetime displayFormat="h:mm A" pickerFormat="h mm A" [(ngModel)]="inputData.inc_time" [ngModelOptions]="{standalone: true}"></ion-datetime>
      </ion-item>

      <ion-item>
        <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Description</ion-label>
        <ion-textarea rows="5" [(ngModel)]="inputData.inc_description" [ngModelOptions]="{standalone: true}" required></ion-textarea>
      </ion-item>

      <ion-item>
        <ion-label floating [ngStyle]="{'color': '#808080'}">Location</ion-label>
        <ion-input [(ngModel)]="inputData.location"  [ngModelOptions]="{standalone: true}" required></ion-input>
      </ion-item>

      <ion-item>
        <ion-label floating [ngStyle]="{'color': '#808080'}">Projects/Floors</ion-label>
        <ion-input [(ngModel)]="inputData.project"  [ngModelOptions]="{standalone: true}" required></ion-input>
      </ion-item>
    </ion-list>

      <button [disabled]="inputData.inc_type == '' || inputData.inc_title == ''||inputData.inc_description == ''|| inputData.location == '' || inputData.project == ''" ion-button type="submit" style="width:90%; margin-right:5%; margin-left:5%;">Submit</button>

  </form>

</ion-content>
````

**incidents.add.ts**
````
import { Component } from '@angular/core';
import { NavController, NavParams, AlertController } from 'ionic-angular';

import { IncidentsReportPage } from '../incidents-report/incidents-report';

//import firebase
import { AngularFireDatabase } from 'angularfire2/database';
import { ServerValue } from '@firebase/database';
//end import firebase

@Component({
  selector: 'page-incidents-add',
  templateUrl: 'incidents-add.html',
})
export class IncidentsAddPage {

    today = new Date(Date.now());
 
    dd = ''
    mm = ''
    hour = ''
    minute = ''
  
    inputData = {
      inc_type: '',
      inc_title: '',
      inc_time: '',
      inc_description: '',
      location: '',
      project: ''
    }
  
    //add private db: AngularFireDatabase
    constructor(private db: AngularFireDatabase, public navCtrl: NavController, public navParams: NavParams, public alertCtrl: AlertController) {
     
      this.datetime()
      
    }
  
    //set date format
    datetime(){
      
      if(this.today.getDate() < 10){
        this.dd = '0'+this.today.getDate()
      }else{
        this.dd = ''+this.today.getDate()     
      }
  
      if(this.today.getMonth() < 9){
        this.mm = '0'+(this.today.getMonth()+1)
      }else{
        this.mm = ''+(this.today.getMonth()+1)    
      }
  
      if(this.today.getHours() < 10){
        this.hour = '0'+this.today.getHours()
      }else{
        this.hour = ''+this.today.getHours()
      }
  
      if(this.today.getMinutes() < 10){
        this.minute = '0'+this.today.getMinutes()
      }else{
        this.minute = ''+this.today.getMinutes()
      }
  
      this.inputData.inc_time = this.today.getFullYear() +'-'+ this.mm +'-'+ this.dd+'T'+this.hour +':'+ this.minute+':00+08:00'
    }
  
    onSubmit(){
      this.db.list('/incident_report').push({
        incident_type:  this.inputData.inc_type,
        incident_title:  this.inputData.inc_title,
        incident_time:  this.inputData.inc_time,
        incident_description:  this.inputData.inc_description,
        location:  this.inputData.location,
        projects_floors:  this.inputData.project,
        time_report: ServerValue.TIMESTAMP,
        status: 'IN PROGRESS'
      });
  
      this.showAlert()
    }
  
    showAlert() {
      let alert = this.alertCtrl.create({
        title: 'Successful !',
        subTitle: 'Your incident recorded !',
        buttons: ['OK']
      });
      alert.onDidDismiss(res => {

        this.navCtrl.setRoot (IncidentsReportPage);
      })
      alert.present();
    }
  }
````

**incidents-chart.html**
````
<ion-header>

  <ion-navbar>
    <button ion-button menuToggle>
      <ion-icon name="menu"></ion-icon>
    </button>
    <ion-title>Incidents Chart</ion-title>
  </ion-navbar>

</ion-header>

<ion-content padding>
  <ion-card>
    
    <ion-card-header>
        Incident Type
    </ion-card-header>

    <ion-card-content>
      <canvas #doughnutCanvas></canvas>
    </ion-card-content>
  </ion-card>

  <ion-card>
    <ion-card-header>
      Incidents in This Year
    </ion-card-header>

    <ion-item>
      <ion-label [ngStyle]="{'color': '#808080'}">Incident Date</ion-label>
      <ion-select [(ngModel)]="selectYear2" [ngModelOptions]="{standalone: true}" (ionChange)='updateData(selectYear2)'>
        <ion-option>{{selectYear}}</ion-option>
        <ion-option>{{selectYear-1}}</ion-option>
        <ion-option>{{selectYear-2}}</ion-option>
        <ion-option>{{selectYear-3}}</ion-option>
        <ion-option>{{selectYear-4}}</ion-option>
        <ion-option>{{selectYear-5}}</ion-option>
        <ion-option>{{selectYear-6}}</ion-option>
        <ion-option>{{selectYear-7}}</ion-option>
        <ion-option>{{selectYear-8}}</ion-option>
        <ion-option>{{selectYear-9}}</ion-option>
      </ion-select>
    </ion-item>

    <ion-card-content>
      <canvas #barCanvas></canvas>
    </ion-card-content>
  </ion-card>

  <ion-card>
    <ion-card-header>
      Incidents in This Five Year
    </ion-card-header>
    <ion-card-content>
      <canvas #lineCanvas></canvas>
    </ion-card-content>
  </ion-card>

</ion-content>
````

**incidents-chart.ts**
````
import { Component, ViewChild } from '@angular/core';
import { NavController, NavParams } from 'ionic-angular';
import chartJs from 'chart.js';

//import firebase
import { AngularFireDatabase } from 'angularfire2/database';
import { Observable } from 'rxjs/Observable';
//end import firebase

@Component({
  selector: 'page-incidents-chart',
  templateUrl: 'incidents-chart.html',
})
export class IncidentsChartPage {

  @ViewChild('doughnutCanvas') doughnutCanvas;
  @ViewChild('barCanvas') barCanvas;
  @ViewChild('lineCanvas') lineCanvas;

  doughnutChart: any;
  barChart: any;
  lineChart: any;

  selectedItem2: any;

  today = new Date(Date.now());
  selectYear
  selectYear2

  count1
  count2
  count3
  count4
  date1
  date2
  month1  
  month2 
  month3  
  month4  
  month5  
  month6  
  month7  
  month8  
  month9  
  month10  
  month11  
  month12
  yearData1
  yearData2
  yearData3
  yearData4
  yearData5

  items: Observable<any[]>;


  constructor(private db: AngularFireDatabase, public navCtrl: NavController, public navParams: NavParams) {

    this.selectedItem2 = navParams.get('item2');

    this.selectYear = this.today.getFullYear()    

    if(this.selectedItem2){
      this.selectYear2 = this.selectedItem2
    }else{
      this.selectYear2 = this.today.getFullYear()
    }

    this.getdata('Reportable Incident')
    this.items.subscribe(result => { this.count1 =(result.length)})

    this.getdata('Non-Reportable Incident')
    this.items.subscribe(result => { this.count2 =(result.length)})

    this.getdata('Property Damage')
    this.items.subscribe(result => { this.count3 =(result.length)})

    this.getdata('DG Spillage')
    this.items.subscribe(result => { this.count4 =(result.length)})

    this.getCountByDate(this.selectYear2,'01','01')
    this.items.subscribe(result => { this.month1 =(result.length)})
    this.getCountByDate(this.selectYear2,'02','02')
    this.items.subscribe(result => { this.month2 =(result.length)})
    this.getCountByDate(this.selectYear2,'03','03')
    this.items.subscribe(result => { this.month3 =(result.length)})
    this.getCountByDate(this.selectYear2,'04','04')
    this.items.subscribe(result => { this.month4 =(result.length)})
    this.getCountByDate(this.selectYear2,'05','05')
    this.items.subscribe(result => { this.month5 =(result.length)})
    this.getCountByDate(this.selectYear2,'06','06')
    this.items.subscribe(result => { this.month6 =(result.length)})
    this.getCountByDate(this.selectYear2,'07','07')
    this.items.subscribe(result => { this.month7 =(result.length)})
    this.getCountByDate(this.selectYear2,'08','08')
    this.items.subscribe(result => { this.month8 =(result.length)})
    this.getCountByDate(this.selectYear2,'09','09')
    this.items.subscribe(result => { this.month9 =(result.length)})
    this.getCountByDate(this.selectYear2,'10','10')
    this.items.subscribe(result => { this.month10 =(result.length)})
    this.getCountByDate(this.selectYear2,'11','11')
    this.items.subscribe(result => { this.month11 =(result.length)})
    this.getCountByDate(this.selectYear2,'12','12')
    this.items.subscribe(result => { this.month12 =(result.length)})
    
    this.getCountByDate(this.today.getFullYear(),'01','12')
    this.items.subscribe(result => { this.yearData1 =(result.length)})
    this.getCountByDate(this.today.getFullYear()-1,'01','12')
    this.items.subscribe(result => { this.yearData2 =(result.length)})
    this.getCountByDate(this.today.getFullYear()-2,'01','12')
    this.items.subscribe(result => { this.yearData3 =(result.length)})
    this.getCountByDate(this.today.getFullYear()-3,'01','12')
    this.items.subscribe(result => { this.yearData4 =(result.length)})
    this.getCountByDate(this.today.getFullYear()-4,'01','12')
    this.items.subscribe(result => { this.yearData5 =(result.length)})
  }

  updateData(item2) {
    this.navCtrl.setRoot (IncidentsChartPage ,{
      item2: item2
    });
  }

  getdata(equal){

    this.items = this.db.list('/incident_report', ref => ref.orderByChild('incident_type').equalTo(equal)).snapshotChanges()
  }

  getCountByDate(year,monthStart,monthEnd){

    this.date1 =  year+'-'+monthStart+'-01T00:00:00+08:00'
    this.date2 =  year+'-'+monthEnd+'-31T23:59:59+08:00'
    this.items = this.db.list('/incident_report', ref => ref.orderByChild('incident_time').startAt(this.date1).endAt(this.date2)).snapshotChanges()
  }

  ngAfterViewInit() {
    setTimeout(() => {
      this.doughnutChart = this.getDoughnutChart();
      this.barChart = this.getBarChart();
      this.lineChart = this.getLineChart();
    }, 150);
  }


  getChart(context, chartType, data, options?) {
    return new chartJs(context, {
      data,
      options,
      type: chartType,
    });
  }

  getDoughnutChart() {
    const data = {
      labels: ['Reportable Incident', 'Non-Reportable Incident', 'Property Damage', 'DG Spillage'],
      datasets: [{
        label: '# of Votes',
        data: [this.count1, this.count2, this.count3, this.count4],
        backgroundColor: [
          'rgba(255, 99, 132, 0.2)',
          'rgba(54, 162, 235, 0.2)',
          'rgba(153, 102, 255, 0.2)',
          'rgba(255, 159, 64, 0.2)'
        ],
        hoverBackgroundColor: ['#FF6384', '#36A2EB', '#9900FF', '#FF9900',]
      }]
    };

    return this.getChart(this.doughnutCanvas.nativeElement, 'doughnut', data);
  }

  getBarChart() {
    const data = {
      labels: ['January', 'February', 'March', 'April', 'May', 'June', 'July','August','September','October','November','December'],
      datasets: [{
        label: '',
        data: [this.month1, this.month2, this.month3, this.month4, this.month5, this.month6, this.month7, this.month8, this.month9, this.month10, this.month11, this.month12],
        backgroundColor: [
          'rgba(255, 99, 132, 0.2)',
          'rgba(54, 162, 235, 0.2)',
          'rgba(255, 206, 86, 0.2)',
          'rgba(75, 192, 192, 0.2)',
          'rgba(153, 102, 255, 0.2)',
          'rgba(255, 159, 64, 0.2)',
          'rgba(255, 99, 132, 0.2)',
          'rgba(54, 162, 235, 0.2)',
          'rgba(255, 206, 86, 0.2)',
          'rgba(75, 192, 192, 0.2)',
          'rgba(153, 102, 255, 0.2)',
          'rgba(255, 159, 64, 0.2)'
        ],
        borderColor: [
          'rgba(255,99,132,1)',
          'rgba(54, 162, 235, 1)',
          'rgba(255, 206, 86, 1)',
          'rgba(75, 192, 192, 1)',
          'rgba(153, 102, 255, 1)',
          'rgba(255, 159, 64, 1)',
          'rgba(255,99,132,1)',
          'rgba(54, 162, 235, 1)',
          'rgba(255, 206, 86, 1)',
          'rgba(75, 192, 192, 1)',
          'rgba(153, 102, 255, 1)',
          'rgba(255, 159, 64, 1)'
        ],
        borderWidth: 1
      }]
    };

    const options = {
      legend: {
        display: false
      },
      scales: {
        yAxes: [{
          ticks: {
            beginAtZero: true
          }
        }]
      }
    };

    return this.getChart(this.barCanvas.nativeElement, 'bar', data, options);
  }

  getLineChart() {
    const data = {
      labels: [this.today.getFullYear()-4, this.today.getFullYear()-3 , this.today.getFullYear()-2, this.today.getFullYear()-1, this.today.getFullYear()],
      datasets: [
        {
          label: 'My First dataset',
          fill: false,
          lineTension: 0.1,
          backgroundColor: 'rgba(75,192,192,0.4)',
          borderColor: 'rgba(75,192,192,1)',
          borderCapStyle: 'butt',
          borderDash: [],
          borderDashOffset: 0.0,
          borderJoinStyle: 'miter',
          pointBorderColor: 'rgba(75,192,192,1)',
          pointBackgroundColor: '#fff',
          pointBorderWidth: 1,
          pointHoverRadius: 5,
          pointHoverBackgroundColor: 'rgba(75,192,192,1)',
          pointHoverBorderColor: 'rgba(220,220,220,1)',
          pointHoverBorderWidth: 2,
          pointRadius: 1,
          pointHitRadius: 10,
          data: [this.yearData5, this.yearData4, this.yearData3, this.yearData2, this.yearData1],
          spanGaps: false,
        }
      ]
    };

    const options = {
      legend: {
        display: false
      }
    };

    return this.getChart(this.lineCanvas.nativeElement, 'line', data, options);
  }
}
````

**incidents-report.html**
````
<ion-header>
  <ion-navbar>
    <button ion-button menuToggle>
      <ion-icon name="menu"></ion-icon>
    </button>
    <ion-title>Incidents Report</ion-title>
  </ion-navbar>

</ion-header>


<ion-content padding>

  <div *ngIf="!selectedItem && !editItem" >
    <ion-list *ngFor="let item of items | async">
      <button ion-item *ngIf="item.status =='IN PROGRESS'" (click)="itemTapped(item)" [ngStyle]="{'background-color': '#ffffcc'}">
        {{item.incident_title}}
        <p> {{item.incident_type}}</p>
        <p>By {{item.user_id}}HaHaHa</p>
        
        <div class="item-note" item-end>
          <button ion-button style="width: 90px;" color="secondary" *ngIf="item.status =='APPROVED'">{{item.status}}</button>
          <button ion-button style="width: 90px;" [ngStyle]="{'background-color': '#FFA500'}" *ngIf="item.status =='IN PROGRESS'">{{item.status}}</button>
          <button ion-button style="width: 90px;" color="danger" *ngIf="item.status =='REJECTED'">{{item.status}}</button>
          <br>
          <p>{{item.time_report | date:'hh:mm a'}}</p>
          <p>{{item.time_report | date:'dd MMM yyyy'}}</p>
        </div>
      </button>

      <button ion-item *ngIf="item.status !='IN PROGRESS'" (click)="itemTapped(item)">
          {{item.incident_title}}
          <p> {{item.incident_type}}</p>
          <p>By {{item.user_id}}HaHaHa</p>
          
          <div class="item-note" item-end>
            <button ion-button style="width: 90px;" color="secondary" *ngIf="item.status =='APPROVED'">{{item.status}}</button>
            <button ion-button style="width: 90px;" [ngStyle]="{'background-color': '#FFA500'}" *ngIf="item.status =='IN PROGRESS'">{{item.status}}</button>
            <button ion-button style="width: 90px;" color="danger" *ngIf="item.status =='REJECTED'">{{item.status}}</button>
            <br>
            <p>{{item.time_report | date:'hh:mm a'}}</p>
            <p>{{item.time_report | date:'dd MMM yyyy'}}</p>
          </div>
        </button>

    </ion-list>
  </div>

    <div *ngIf="selectedItem">

      <font color="#808080">Incident Title</font><br>
      <font size="4">{{selectedItem.incident_title}}</font><br><br>
  
      <font color="#808080">Incident Type</font><br>
      <font size="4">{{selectedItem.incident_type}}</font><br><br>
    
      <font color="#808080">Incident Time</font><br>
      <font size="4">{{selectedItem.incident_time | date:'hh:mm a, dd MMM yyyy'}}</font><br><br>
  
      <font color="#808080">Incident Description</font><br>
      <font size="4">{{selectedItem.incident_description}}</font><br><br>
    
      <font color="#808080">Location</font><br>
      <font size="4">{{selectedItem.location}}</font><br><br>
    
      <font color="#808080">Projects/Floors</font><br>
      <font size="4">{{selectedItem.projects_floors}}</font><br><br>

      <font color="#808080">Status</font><br>
      <font size="4" color='green' *ngIf="selectedItem.status =='APPROVED'">{{selectedItem.status}}</font>
      <font size="4" color='#FFA500' *ngIf="selectedItem.status =='IN PROGRESS'">{{selectedItem.status}}</font>
      <font size="4" color='red' *ngIf="selectedItem.status =='REJECTED'">{{selectedItem.status}}</font><br><br>

      <button ion-button style="width: 90px;" color="secondary" (click)="approve(selectedItem.incident_title,selectedItem.key)">APPROVE</button>
      <button ion-button style="width: 90px;" color="danger" (click)="rejectConfirm(selectedItem.incident_title,selectedItem.key)">REJECT</button>
      <button ion-button (click)="edit(selectedItem)">Edit</button>

    </div>

    <div *ngIf="editItem">

        <ion-list>

            <ion-item>
              <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Type</ion-label>
              <ion-select [(ngModel)]="editItem.incident_type" [ngModelOptions]="{standalone: true}" required>
                <ion-option value="Reportable Incident">Reportable Incident</ion-option>
                <ion-option value="Non-Reportable Incident">Non-Reportable Incident</ion-option>
                <ion-option value="Property Damage">Property Damage</ion-option>
                <ion-option value="DG Spillage">DG Spillage</ion-option>
              </ion-select>
            </ion-item>
      
            <ion-item>
              <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Title</ion-label>
              <ion-input [(ngModel)]="editItem.incident_title" [ngModelOptions]="{standalone: true}" required></ion-input>
            </ion-item>
      
            <ion-item>
              <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Date</ion-label>
              <ion-datetime displayFormat="DD MMM YYYY" pickerFormat="DD MMM YYYY" [(ngModel)]="editItem.incident_time" [ngModelOptions]="{standalone: true}"></ion-datetime>
            </ion-item>
        
            <ion-item>
              <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Time</ion-label>
              <ion-datetime displayFormat="h:mm A" pickerFormat="h mm A" [(ngModel)]="editItem.incident_time" [ngModelOptions]="{standalone: true}"></ion-datetime>
            </ion-item>
      
            <ion-item>
              <ion-label floating [ngStyle]="{'color': '#808080'}">Incident Description</ion-label>
              <ion-textarea rows="5" [(ngModel)]="editItem.incident_description" [ngModelOptions]="{standalone: true}" required></ion-textarea>
            </ion-item>
      
            <ion-item>
              <ion-label floating [ngStyle]="{'color': '#808080'}">Location</ion-label>
              <ion-input [(ngModel)]="editItem.location"  [ngModelOptions]="{standalone: true}" required></ion-input>
            </ion-item>
      
            <ion-item>
              <ion-label floating [ngStyle]="{'color': '#808080'}">Projects/Floors</ion-label>
              <ion-input [(ngModel)]="editItem.projects_floors"  [ngModelOptions]="{standalone: true}" required></ion-input>
            </ion-item>
          </ion-list>
  
        <button ion-button (click)="update(editItem.key)" [disabled]="editItem.incident_type == '' || editItem.incident_title == ''|| editItem.incident_description == '' || editItem.location == '' || editItem.projects_floors == ''">Update</button>
        <button ion-button [ngStyle]="{'background-color': '#FFA500'}" (click)="deleteConfirm(editItem.incident_title,editItem.key)">Delete</button>
  
      </div>
  
</ion-content>
````

**incidents-report.ts**
````
import { Component } from '@angular/core';
import { NavController, NavParams, AlertController } from 'ionic-angular';

//import firebase
import { AngularFireDatabase } from 'angularfire2/database';
import { Observable } from 'rxjs/Observable';
//end import firebase

@Component({
  selector: 'page-incidents-report',
  templateUrl: 'incidents-report.html',
})
export class IncidentsReportPage {
  selectedItem: any;
  editItem: any;
  asd

  items: Observable<any[]>;

  constructor(private db: AngularFireDatabase, public navCtrl: NavController, public navParams: NavParams,public alertCtrl: AlertController) {

    this.selectedItem = navParams.get('item');
    this.editItem = navParams.get('edit');

    this.items = this.db.list('/incident_report', ref => ref.orderByChild('time_report')).snapshotChanges().map(
      change => {
        return change.map(
          c=>({
          key:c.payload.key,
          ...c.payload.val(),
          }));
      }).map((array) => array.reverse());

      this.asd = this.items['-LBQ9mKlEe2MYgVNTE1K']

  }

  approve(itemTitle,itemKey){
    this.db.list('/incident_report').update(itemKey,{ status: 'APPROVED' });
    this.showAlert(itemTitle,'approved')
  }

  reject(itemTitle,itemKey){
    this.db.list('/incident_report').update(itemKey,{ status: 'REJECTED' });
    this.showAlert(itemTitle,'rejected')
  }

  rejectConfirm(itemTitle,itemKey) {
    let alert = this.alertCtrl.create({
      title: 'Confirm purchase',
      message: 'Do you want reject '+itemTitle+' incident ?',
      buttons: [
        {
          text: 'Cancel',
          role: 'cancel',
        },
        {
          text: 'Reject',
          handler: () => {
            this.reject(itemTitle,itemKey)
          }
        }
      ]
    });
    alert.present();
  }

  edit(edit){
    this.navCtrl.push(IncidentsReportPage, {
      edit: edit
    });
  }

  update(itemKey){
    this.db.list('/incident_report').update(itemKey,{
      incident_type:  this.editItem.incident_type,
      incident_title:  this.editItem.incident_title,
      incident_time:  this.editItem.incident_time,
      incident_description:  this.editItem.incident_description,
      location:  this.editItem.location,
      projects_floors:  this.editItem.projects_floors
    })

    this.showAlert(this.editItem.incident_title,'updated')
  }

  delete(itemTitle,itemKey){
    this.db.list('/incident_report').remove(itemKey);
    this.showAlert(itemTitle,'deleted')
  }

  deleteConfirm(itemTitle,itemKey) {
    let alert = this.alertCtrl.create({
      title: 'Confirm purchase',
      message: 'Do you want delete '+itemTitle+' incident ?',
      buttons: [
        {
          text: 'Cancel',
          role: 'cancel',
        },
        {
          text: 'Delete',
          handler: () => {
            this.delete(itemTitle,itemKey)
          }
        }
      ]
    });
    alert.present();
  }

  showAlert(itemTitle,action) {
    let alert = this.alertCtrl.create({
      title: 'Successful !',
      message: itemTitle+' incident '+action+'!',
      buttons: ['OK']
    });
    alert.onDidDismiss(res => {
      if(action=='updated'){
        this.navCtrl.pop()
      }else{
        this.navCtrl.setRoot (IncidentsReportPage);
      }
    })
    alert.present();
  }
  
  itemTapped(item) {
    // That's right, we're pushing to ourselves!
    this.navCtrl.push(IncidentsReportPage, {
      item: item
    });
  }
}
````