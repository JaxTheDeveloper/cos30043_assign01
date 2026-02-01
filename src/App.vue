  <script>
  export default {
    data() {
      return {
        // hardcoded data (safe & reliable)
        events: [
          { eventid: 'EVT10001', eventname: 'Tech Innovations Conference', category: 'Technology', durationhour: 8 },
          { eventid: 'EVT10002', eventname: 'Startup Pitch Day', category: 'Business', durationhour: 6 },
          { eventid: 'EVT10003', eventname: 'AI & Machine Learning Summit', category: 'Technology', durationhour: 10 },
          { eventid: 'EVT10004', eventname: 'Cybersecurity Workshop', category: 'Technology', durationhour: 4 },
          { eventid: 'EVT10005', eventname: 'Digital Marketing Bootcamp', category: 'Marketing', durationhour: 6 },
          { eventid: 'EVT10006', eventname: 'Blockchain and Cryptocurrency', category: 'Finance', durationhour: 5 },
          { eventid: 'EVT10007', eventname: 'Entrepreneurship Forum', category: 'Business', durationhour: 7 },
          { eventid: 'EVT10008', eventname: 'Data Science Hackathon', category: 'Technology', durationhour: 12 },
          { eventid: 'EVT10009', eventname: 'Leadership and Management Summit', category: 'Business', durationhour: 9 },
          { eventid: 'EVT10010', eventname: 'E-commerce Strategies', category: 'Marketing', durationhour: 6 },
          { eventid: 'EVT10011', eventname: 'AI for Business', category: 'Business', durationhour: 8 },
          { eventid: 'EVT10012', eventname: 'IoT & Smart Devices Expo', category: 'Technology', durationhour: 7 },
          { eventid: 'EVT10013', eventname: 'Brand Strategy and Growth', category: 'Marketing', durationhour: 5 },
          { eventid: 'EVT10014', eventname: 'Investment and Wealth Management', category: 'Finance', durationhour: 6 },
          { eventid: 'EVT10015', eventname: 'Financial Technology (FinTech) Summit', category: 'Finance', durationhour: 8 },
          { eventid: 'EVT10016', eventname: 'AI Ethics and Regulations', category: 'Technology', durationhour: 4 },
          { eventid: 'EVT10017', eventname: 'Business Analytics Workshop', category: 'Business', durationhour: 6 },
          { eventid: 'EVT10018', eventname: 'SEO and Content Marketing', category: 'Marketing', durationhour: 7 },
          { eventid: 'EVT10019', eventname: 'Cryptocurrency Investment Strategies', category: 'Finance', durationhour: 9 },
          { eventid: 'EVT10020', eventname: 'Social Media Marketing Trends', category: 'Marketing', durationhour: 5 }
        ],

        // why choose us data
        why_choose_us_items: [
          { title: "We host all kinds of events", desc: "We totally have no idea! We just base our events on a java object file tee-hee" },
          { title: "Non-existent team", desc: "Our professionals (should we find them later) will be in charge of helping you register for any event you like." },
          { title: "Expensive execution", desc: "All events will take place on the geo-stationary orbit around Earth. Look at the hero picture and get a hint, duh?" },
          { title: "Variable event execution", desc: "Depending on quite a lot of factors, launch windows, meteorological data, and our best effort to prevent a Keressler syndrome, your event may be delayed days, or even weeks." },
          { title: "NASA-APPROVED, BABY!", desc: "Due to our event execution circumstances, we are often outsourced by NASA. The event participants, you ask? REPURPOSED INTO SATELLITE PAYLOAD!!" },
          { title: "Strong communication", desc: "This is a redeeming feature of our spa... ahem. event coordinating program. All communication are done using high-gain antennas." }
        ],

        // pagination and stuff filter vars
        // i am tired of writing all these
        events_per_page: 6,
        current_page: 1,
        search_event_id: '',
        search_event_name: '',
        search_event_duration: '',
        table_category_filter: 'All', // filter for the table

        // registration form vars
        form_user: '',
        form_password: '',
        form_password_confirm: '',
        
        // bloody business category for the form
        form_event_category: 'Business', 
        
        form_event_name: "",
      }
    },

    methods: {
      // simple page switcher
      change_page(page_index) {
        this.current_page = page_index
      },
    },

    computed: {
      // table filtering logic
      filtered_events() {
        return this.events.filter((event) => {
          // filter by id (case insensitive)
          const match_id = event.eventid.toLowerCase().includes(this.search_event_id.toLowerCase())
          
          // filter by name (case insensitive)
          const match_name = event.eventname.toLowerCase().includes(this.search_event_name.toLowerCase())
          
          // filter by duration
          let match_duration = true
          if (this.search_event_duration) {
            // convert number to string to compare
            match_duration = String(event.durationhour).includes(this.search_event_duration)
          }

          // filter by category radio button
          const match_category = this.table_category_filter === 'All' ? true : event.category === this.table_category_filter

          return match_id && match_name && match_duration && match_category
        })
      },

      // calculate total pages
      number_of_pages() {
        return Math.ceil(this.filtered_events.length / this.events_per_page)
      },

      // slice the array for the current page
      events_on_current_page() {
        const start = (this.current_page - 1) * this.events_per_page
        const end = start + this.events_per_page
        return this.filtered_events.slice(start, end)
      },

      // registration form logic
      
      // checks if passwords match
      passwords_match() {
        return this.form_password === this.form_password_confirm
      },

      // returns list of events for the dropdown based on selected category
      form_available_events() {
        // if we wanted 'all' in the form, we could add logic here, 
        // but form usually filters strictly by category
        if (this.form_event_category === 'All') {
          return this.events
        }
        return this.events.filter((event) => {
          return event.category === this.form_event_category
        })
      },
    },

    watch: {
      // reset to page 1 if user types in search boxes
      filtered_events() {
        this.current_page = 1
      },

      // clear the dropdown selection if user changes the category radio
      form_event_category() {
        this.form_event_name = ""
      }
    },
  }
  </script>

  <template>
    <nav aria-label="Main" class="navbar navbar-dark bg-dark mb-0">
      <div class="container-fluid justify-content-center">
        <span class="navbar-brand mb-0 h1 fs-2">Event Management System</span>
      </div>
    </nav>

    <div class="hero-image-container">
      <img src="https://images.squarespace-cdn.com/content/v1/5c95f8d416b640656eb7765a/1649634730561-VP7D4ENXSIGHOXWO0Z7H/Mercury_title_WebsiteBanners.jpg?format=2500w" class="img-fluid w-100" alt="Event Management Banner" style="height: 300px; object-fit: cover;">
    </div>

    <div class="container mt-5">
      
      <section id="why-choose-us" class="mb-5 text-center">
        <h2 class="mb-4">Why? Choose Us!</h2>
        <div class="row g-4">
          <div 
            class="col-12 col-md-6 col-lg-4" 
            v-for="(item, index) in why_choose_us_items" 
            :key="index"
          >
            <div class="card h-100 shadow-sm border-0 custom-card">
              <div class="card-body">
                <h5 class="card-title fw-bold text-secondary">{{ item.title }}</h5>
                <p class="card-text text-secondary">{{ item.desc }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <hr class="my-5">

      <section id="event-information">
        <h2 class="text-center mb-4">Event Information</h2>
        
        <div class="row g-3 mb-4 p-3 bg-light rounded shadow-sm">
          <div class="col-md-4">
            <label for="filter-event-id" class="form-label small text-black">Filter by ID</label>
            <input id="filter-event-id" class="form-control" v-model="search_event_id" type="text" placeholder="e.g. EVT10001" />
          </div>
          <div class="col-md-4">
            <label for="filter-event-name" class="form-label small text-black">Filter by Name</label>
            <input id="filter-event-name" class="form-control" v-model="search_event_name" type="text" placeholder="e.g. Tech Conference" />
          </div>
          <div class="col-md-4">
            <label for="filter-event-duration" class="form-label small text-black">Filter by Duration</label>
            <input id="filter-event-duration" class="form-control" v-model="search_event_duration" type="text" placeholder="e.g. 8" />
          </div>
          
          <div class="col-12 mt-3 text-center">
              <span class="me-3 fw-bold">Category:</span>
              
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" v-model="table_category_filter" value="All" id="tbl-cat-all">
                <label class="form-check-label" for="tbl-cat-all">All</label>
              </div>
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" v-model="table_category_filter" value="Business" id="tbl-cat-bus">
                <label class="form-check-label" for="tbl-cat-bus">Business</label>
              </div>
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" v-model="table_category_filter" value="Technology" id="tbl-cat-tech">
                <label class="form-check-label" for="tbl-cat-tech">Technology</label>
              </div>
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" v-model="table_category_filter" value="Finance" id="tbl-cat-fin">
                <label class="form-check-label" for="tbl-cat-fin">Finance</label>
              </div>
              <div class="form-check form-check-inline">
                <input class="form-check-input" type="radio" v-model="table_category_filter" value="Marketing" id="tbl-cat-mark">
                <label class="form-check-label" for="tbl-cat-mark">Marketing</label>
              </div>
          </div>
        </div>

        <div class="table-responsive">
          <table class="table table-hover align-middle">
            <thead class="table-dark">
              <tr>
                <th scope="col">Event ID</th>
                <th scope="col">Event Name</th>
                <th scope="col">Category</th>
                <th scope="col">Duration (Hours)</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="event in events_on_current_page" :key="event.eventid">
                <td class="fw-bold">{{ event.eventid }}</td>
                <td>{{ event.eventname }}</td>
                <td><span class="badge bg-secondary">{{ event.category }}</span></td>
                <td>{{ event.durationhour }}</td>
              </tr>
              <tr v-if="events_on_current_page.length === 0">
                <td colspan="4" class="text-center py-4 text-muted">No events found matching your criteria.</td>
              </tr>
            </tbody>
          </table>
        </div>

        <nav aria-label="Pagination" v-if="number_of_pages > 1" class="mt-3">
          <ul class="pagination justify-content-center">
            <li class="page-item" :class="{ disabled: current_page <= 1 }">
              <button class="page-link" @click="current_page--">Previous</button>
            </li>
            <li 
              class="page-item" 
              v-for="page_idx in number_of_pages" 
              :key="page_idx" 
              :class="{ active: page_idx === current_page }"
            >
              <button class="page-link" @click="change_page(page_idx)">{{ page_idx }}</button>
            </li>
            <li class="page-item" :class="{ disabled: current_page >= number_of_pages }">
              <button class="page-link" @click="current_page++">Next</button>
            </li>
          </ul>
        </nav>
      </section>

      <hr class="my-5">

      <section id="registration-form" class="mb-5">
        <h2 class="text-center mb-4">Registration Form</h2>
        
        <div class="row justify-content-center">
          <div class="col-md-8 col-lg-6">
            <div class="card shadow p-4 border-top border-secondary border-4">
              <form @submit.prevent>
                
                <h5 class="mb-3 text-secondary">Login Information</h5>
                <div class="mb-3">
                  <label for="username" class="form-label">Username</label>
                  <input type="text" class="form-control" id="username" required v-model="form_user" />
                </div>

                <div class="mb-3">
                  <label for="password" class="form-label">Password</label>
                  <input type="password" class="form-control" id="password" required v-model="form_password" />
                </div>

                <div class="mb-3">
                  <label for="confirmPassword" class="form-label">Confirm Password</label>
                  <input type="password" class="form-control" id="confirmPassword" required v-model="form_password_confirm" />
                  <div v-if="!passwords_match" role="alert" class="text-danger small fw-bold mt-1">
                    * Passwords do not match.
                  </div>
                </div>
                
                <hr>

                <h5 class="mb-3 text-secondary">Event Selection</h5>
                
                <div class="mb-3">
                  <label class="form-label d-block fw-bold">Event Category</label>
                  
                  <div class="form-check form-check-inline">
                    <input class="form-check-input" type="radio" v-model="form_event_category" id="form-bus" value="Business" />
                    <label class="form-check-label" for="form-bus">Business</label>
                  </div>

                  <div class="form-check form-check-inline">
                    <input class="form-check-input" type="radio" v-model="form_event_category" id="form-tech" value="Technology" />
                    <label class="form-check-label" for="form-tech">Technology</label>
                  </div>

                  <div class="form-check form-check-inline">
                    <input class="form-check-input" type="radio" v-model="form_event_category" id="form-fin" value="Finance" />
                    <label class="form-check-label" for="form-fin">Finance</label>
                  </div>

                  <div class="form-check form-check-inline">
                    <input class="form-check-input" type="radio" v-model="form_event_category" id="form-mark" value="Marketing" />
                    <label class="form-check-label" for="form-mark">Marketing</label>
                  </div>
                </div>

                <div class="mb-4">
                  <label for="eventName" class="form-label">Event Name</label>
                  <select class="form-select" v-model="form_event_name" id="eventName">
                    <option disabled value="">Select an event</option>
                    <option v-for="event in form_available_events" :key="event.eventid" :value="event.eventname">
                      {{ event.eventname }}
                    </option>
                  </select>
                </div>

                <div v-if="form_event_name" class="alert alert-info mt-3">
                  <h5 class="alert-heading">Summary</h5>
                  <hr>
                  <ul class="mb-0">
                    <li><strong>Username:</strong> {{ form_user || "Unknown" }}</li>
                    <li><strong>Category:</strong> {{ form_event_category }}</li>
                    <li><strong>Event:</strong> {{ form_event_name }}</li>
                  </ul>
                </div>

                <div class="d-grid mt-4">
                  <button type="submit" class="btn btn-primary btn-lg">Register</button>
                </div>
                
              </form>
            </div>
          </div>
        </div>
      </section>
    </div>
    
    <footer class="bg-dark text-white text-center py-3 mt-auto">
      <small>&copy; 20266 <span lang="ru">система управления событиями</span></small>
    </footer>

  </template>

  <style scoped>
  /* custom card styling for 'why choose us' */
  .custom-card {
    transition: transform 0.2s, box-shadow 0.2s;
  }

  .custom-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0,0,0,0.1) !important;
  }

  /* ensure hero image container handles overflow nicely */
  .hero-image-container {
    overflow: hidden;
    border-bottom: 5px solid #2c2c2c; /* bootstrap primary color strip */
  }
  </style>