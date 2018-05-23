4.1.2 Having target groups with different needs
After having logged in and started a batch operators will stay on the same page until they finish the batch. Everything they need to interact with on the application is available on this page. Other information they might need like batch history and comments is located in the top of the navbar to the left on the webpage. These pages are only accessible with an operator login to prevent from accidental data changes or deletions. Logged in as a supervisor you instead get access to pages with various tables and statistics displayed. So the solution to handle such distinctly different kinds of users is by restricting and allowing different pages depending on what your access is. This way the needs of both target groups can be met within the same application. 



sortRecent() {
    function mergeSorted(a, b) {
      let sorted = new Array(a.length + b.length), i = 0, j = 0, k = 0;
      while (i < a.length && j < b.length) {
        if (a[i].time_stamp > b[j].post_date) {
          sorted[k] = a[i];
          i++;
        } else {
          sorted[k] = b[j];
          j++;
        }
        k++;
      }
      while (i < a.length) {
        sorted[k] = a[i];
        i++;
        k++;
      }
      while (j < b.length) {
        sorted[k] = b[j];
        j++;
        k++;
      }
      return sorted;
    }
    this.recentEvents = mergeSorted(this.prodList, this.commentList)
  }


<div class="card" *ngFor="let event of recentEvents">
          <h5 class="card-header" *ngIf="event.time_stamp">{{ event.time_stamp | date:'yyyy-MM-dd HH:mm:ss' }} | Production data</h5>
          <h5 class="card-header" *ngIf="event.post_date">{{ event.post_date | date:'yyyy-MM-dd HH:mm:ss' }} | Comment</h5>
          <div class="card-body eventCard">
            <div class="card-title">
              <b>{{ event.user_name }}</b>
            </div>
            <div class="row" *ngIf="event.time_stamp">
              <p class="card-text col-md-5">Staff quantity: {{ event.staff_quantity }}</p>
              <p class="card-text col-md-6">Production quantity: {{ event.production_quantity }}</p>
            </div>
            <div class="row" *ngIf="event.post_date">
              <p class="card-text col-md-12">{{ event.text_comment }}</p>
            </div>
          </div>
        </div>