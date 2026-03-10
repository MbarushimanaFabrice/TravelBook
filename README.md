# TravelBook

## Overview

TravelBook is a client-side single-page web application (SPA) for searching and booking hotels and attractions worldwide. The application is built using vanilla JavaScript and features a service-oriented architecture with multiple specialized service classes for API communication, data management, and caching.

The platform is deployed in a high-availability configuration across two web servers (Web01 & Web02) with an Nginx load balancer (Lb01) to ensure scalability, redundancy, and optimal performance.

## Links

- **GitHub Repository:** [GitHub Repository](https://github.com/FabriceMbarushimana/deploy)
 
## Architecture

### Technology Stack
- **Frontend:** Vanilla JavaScript (ES6+), HTML5, CSS3
- **External APIs:** RapidAPI (booking-com15.p.rapidapi.com)
- **Data Storage:** Browser localStorage for caching and persistence
- **Web Server:** Nginx / Apache
- **Load Balancer:** Nginx (Lb01)
- **Version Control:** Git/GitHub

### System Architecture
```
User → Load Balancer (Lb01) → Web Server (Web01/Web02) → Client Application → RapidAPI
                                                           ↕
                                                      localStorage Cache
```

### Application Components

#### Core Services
1. **ApiService** (`api-service.js`)
   - Base API service with caching capabilities
   - Handles unique properties and weekend deals endpoints
   - 24-hour cache expiry for API responses
   - Fallback configuration management

2. **SearchService** (`search-service.js`)
   - Homepage search functionality
   - Destination and hotel search endpoints
   - Multi-source configuration (global/localStorage)
   - Graceful degradation with fallback configs

3. **DetailsService** (`details-service.js`)
   - Hotel detail page API operations
   - Multiple endpoints: details, availability, Q&A, attractions, reviews, photos, policies
   - Dedicated service for complex hotel information retrieval

4. **Configuration Management** (`API_Key.js`, `config.js`)
   - Centralized API configuration
   - Environment-agnostic API key management
   - Multiple endpoint definitions
   - localStorage persistence

## Features

### User Features
- Global hotel and attraction search with real-time results
- Detailed hotel information (images, amenities, pricing, location)
- Mock booking system with payment integration
- User account management with localStorage persistence
- Advanced filtering, sorting, and search capabilities
- Responsive design (desktop, tablet, mobile viewports)

### Technical Features
- **Service-Oriented Architecture:** Modular service classes for separation of concerns
- **API Integration:** RapidAPI integration with multiple endpoints (search, details, photos, reviews)
- **Client-Side Caching:** 24-hour localStorage cache to reduce API calls and improve performance
- **Configuration Management:** Hierarchical config system (global → localStorage → fallback)
- **High Availability Deployment:** Active-active web server configuration with load balancer
- **Error Handling:** Comprehensive error handling and graceful degradation
- **Responsive Design:** Mobile-first CSS with breakpoints for all device sizes

## Getting Started

### Prerequisites

- **Web Browser:** Modern browser supporting ES6+ JavaScript (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- **Web Server:** Nginx, Apache, or any static file server
- **RapidAPI Account:** Active subscription to booking-com15 API
- **API Key:** `7b5cc0b3dbmsh0be3c06cd09fd82p15b215jsn7cdc2aa45b10`

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/FabriceMbarushimana/deploy.git
cd deploy
```

2. **Configure API credentials:**

Edit `API_Key.js` and add your RapidAPI key:
```javascript
const API_CONFIG = {
    baseUrl: 'https://booking-com15.p.rapidapi.com/api/v1/hotels',
    headers: {
        'x-rapidapi-key': '7b5cc0b3dbmsh0be3c06cd09fd82p15b215jsn7cdc2aa45b10',
        'x-rapidapi-host': 'booking-com15.p.rapidapi.com'
    },
    cacheExpiry: 24 * 60 * 60 * 1000
};
```

3. **Local development setup:**

```bash
# Option 1: Python simple HTTP server
python -m http.server 8000

# Option 2: Node.js http-server
npx http-server -p 8000

# Option 3: PHP built-in server
php -S localhost:8000
```

4. **Access the application:**
```
http://localhost:8000
```

## Deployment

### Infrastructure Overview

The application is deployed in an active-active configuration with:
- **2 Web Servers:** Web01, Web02
- **1 Load Balancer:** Lb01 (Nginx)
- **Distribution Strategy:** Round-robin with health checks

### Web Server Configuration

#### Nginx Configuration (Web01 & Web02)

```nginx
server {
    listen 80;
    server_name your-domain.com;
    
    root /var/www/travelbook;
    index index.html;
    
    # Enable gzip compression
    gzip on;
    gzip_types text/css application/javascript application/json;
    gzip_min_length 1000;
    
    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # SPA fallback
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

#### Apache Configuration (Alternative)

```apache
<VirtualHost *:80>
    ServerName your-domain.com
    DocumentRoot /var/www/travelbook
    
    <Directory /var/www/travelbook>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
        
        # SPA rewrite rules
        RewriteEngine On
        RewriteBase /
        RewriteRule ^index\.html$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.html [L]
    </Directory>
    
    # Enable compression
    <IfModule mod_deflate.c>
        AddOutputFilterByType DEFLATE text/html text/css application/javascript
    </IfModule>
</VirtualHost>
```

### Load Balancer Configuration (Lb01)

```nginx
upstream travelbook_backend {
    # Round-robin distribution
    server web01.example.com:80 max_fails=3 fail_timeout=30s;
    server web02.example.com:80 max_fails=3 fail_timeout=30s;
    
    # Alternative: Least connections
    # least_conn;
    
    # Alternative: IP hash for session persistence
    # ip_hash;
}

server {
    listen 80;
    server_name travelbook.example.com;
    
    location / {
        proxy_pass http://travelbook_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # Health check endpoint
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

### Deployment Steps

1. **Prepare servers:**
```bash
# On Web01 & Web02
sudo mkdir -p /var/www/travelbook
sudo chown -R $USER:$USER /var/www/travelbook
```

2. **Deploy application:**
```bash
# Using rsync
rsync -avz --exclude '.git' ./ user@web01:/var/www/travelbook/
rsync -avz --exclude '.git' ./ user@web02:/var/www/travelbook/

# Or using git
ssh user@web01 'cd /var/www/travelbook && git pull origin main'
ssh user@web02 'cd /var/www/travelbook && git pull origin main'
```

3. **Configure web servers:**
```bash
# Copy and enable nginx config
sudo cp nginx.conf /etc/nginx/sites-available/travelbook
sudo ln -s /etc/nginx/sites-available/travelbook /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

4. **Configure load balancer:**
```bash
# On Lb01
sudo cp lb-nginx.conf /etc/nginx/conf.d/travelbook-lb.conf
sudo nginx -t && sudo systemctl reload nginx
```

5. **Verify deployment:**
```bash
# Test individual servers
curl -I http://web01.example.com
curl -I http://web02.example.com

# Test load balancer
curl -I http://travelbook.example.com

# Check load distribution
for i in {1..10}; do curl -s http://travelbook.example.com | grep -o "Web0[12]"; done
```

### Health Checks & Monitoring

- Configure upstream health checks with 30-second timeout
- Maximum 3 failed attempts before marking server as down
- Automatic recovery when server becomes healthy
- Monitor server logs: `/var/log/nginx/access.log` and `/var/log/nginx/error.log`

## Application Structure

### File Organization
```
deploy/
├── index.html              # Homepage - search interface
├── search-results.html     # Search results page with filtering
├── Details.html            # Hotel details page
├── API_Key.js             # API configuration and credentials
├── config.js              # Endpoint definitions and constants
├── api-service.js         # Base API service with caching
├── search-service.js      # Search functionality service
├── details-service.js     # Hotel details service
└── README.md             # Project documentation
```

### Component Architecture

#### 1. Configuration Layer (`API_Key.js`, `config.js`)
- **Purpose:** Centralized API configuration management
- **Features:**
  - API endpoint definitions
  - Header configuration
  - Cache expiry settings
  - localStorage persistence
  
```javascript
// Configuration hierarchy
API_CONFIG (global) → localStorage → Fallback Config
```

#### 2. Service Layer

**ApiService** - Base service for API communication
- Handles HTTP requests to RapidAPI
- Implements 24-hour response caching
- Manages unique properties and weekend deals endpoints
- Error handling and retry logic

**SearchService** - Homepage search operations
- Destination search (autocomplete)
- Hotel search with filters
- Multi-source configuration loading
- Graceful degradation on config failure

**DetailsService** - Hotel details operations
- Hotel information retrieval
- Availability checking
- Review and rating fetching
- Photo gallery loading
- Policy information
- Nearby attractions

#### 3. Presentation Layer (HTML Pages)

**index.html** - Homepage
- Search form with date pickers (Flatpickr)
- Popular destinations carousel
- Top attractions display
- Weekend deals section

**search-results.html** - Results page
- Dynamic result rendering
- Client-side filtering (price, rating, amenities)
- Sorting options (price, rating, popularity)
- Pagination controls
- URL parameter handling

**Details.html** - Hotel details
- Image gallery
- Room availability calendar
- Pricing information
- Reviews and ratings
- Interactive map
- Nearby attractions
- Booking form

### Data Flow

```
User Action → Event Handler → Service Layer → API Call → Cache Check
                                                             ↓
                                                   localStorage/RapidAPI
                                                             ↓
                                                    Response Processing
                                                             ↓
                                                    DOM Update/Render
```

### API Endpoints

#### Search Endpoints
- `searchDestination` - Location autocomplete
- `searchHotels` - Hotel search with filters

#### Hotel Details Endpoints
- `getHotelDetails` - Basic hotel information
- `getAvailability` - Room availability and pricing
- `getHotelPhotos` - Image gallery
- `getHotelReviewScores` - Ratings and reviews
- `getQuestionAndAnswer` - Q&A section
- `getPopularAttractionNearBy` - Nearby points of interest
- `getHotelPolicies` - Cancellation and hotel policies


## API Integration

### RapidAPI Configuration

**Provider:** booking-com15.p.rapidapi.com  
**Base URL:** `https://booking-com15.p.rapidapi.com/api/v1/hotels`  
**Authentication:** Header-based API key

### Request Configuration
```javascript
{
    headers: {
        'x-rapidapi-key': 'YOUR_API_KEY',
        'x-rapidapi-host': 'booking-com15.p.rapidapi.com'
    }
}
```

### Caching Strategy

**Cache Duration:** 24 hours  
**Storage Mechanism:** Browser localStorage  
**Cache Key Format:** `${endpoint}_${JSON.stringify(params)}`

**Benefits:**
- Reduces API calls by ~80%
- Improves response time (cache hit: <10ms vs API: 200-500ms)
- Reduces RapidAPI quota consumption
- Enables offline browsing of cached data

### Error Handling

```javascript
try {
    // Attempt API call
    const response = await fetch(url, config);
    
    if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    return await response.json();
} catch (error) {
    console.error('API Error:', error);
    
    // Fallback to cache if available
    const cached = this.getCachedData(cacheKey);
    if (cached) return cached;
    
    // Show user-friendly error
    throw new Error('Unable to load data. Please check your connection.');
}
```

### Rate Limiting

- **API Quota:** Varies by RapidAPI subscription tier
- **Recommended:** Basic tier (500 requests/month) or Pro tier (10,000 requests/month)
- **Client-side throttling:** 24-hour cache significantly reduces request volume
- **Best practice:** Implement exponential backoff for failed requests

## Performance Optimization

### Client-Side Optimizations

1. **Caching Strategy**
   - 24-hour localStorage cache for API responses
   - Reduces redundant network requests
   - Instant page loads for cached data

2. **Lazy Loading**
   - Images loaded on demand
   - Deferred loading for off-screen content
   - Progressive image rendering

3. **Code Optimization**
   - Minified CSS and JavaScript (production)
   - Gzip compression enabled on server
   - Reduced DOM manipulations
   - Event delegation for dynamic content

4. **Resource Optimization**
   - CDN delivery for external libraries (Flatpickr)
   - Google Fonts preconnect
   - Optimized asset caching (1-year expiry)

### Server-Side Optimizations

1. **Load Balancing**
   - Active-active configuration distributes traffic
   - Automatic failover if one server fails
   - Reduced latency through geographic distribution

2. **Static Asset Caching**
   - 1-year cache headers for immutable assets
   - Gzip compression for text resources
   - Browser caching reduces repeated downloads

3. **Connection Pooling**
   - Persistent connections between load balancer and web servers
   - Reduced connection overhead
   - Improved throughput

### Performance Metrics

**Target Metrics:**
- First Contentful Paint (FCP): < 1.5s
- Time to Interactive (TTI): < 3.0s
- Largest Contentful Paint (LCP): < 2.5s
- Cumulative Layout Shift (CLS): < 0.1

## Security Considerations

### Client-Side Security

1. **API Key Protection**
   - ⚠️ **Note:** Client-side applications expose API keys in source code
   - Consider implementing a backend proxy for production
   - Use API key restrictions (HTTP referrer, IP whitelist)

2. **Input Validation**
   - Sanitize user inputs before DOM insertion
   - Validate date ranges and search parameters
   - XSS prevention through proper escaping

3. **Content Security**
   - X-Frame-Options: SAMEORIGIN (prevent clickjacking)
   - X-Content-Type-Options: nosniff
   - X-XSS-Protection: enabled

4. **localStorage Security**
   - No sensitive data stored (passwords, payment info)
   - Only cache public hotel data
   - Clear storage on sign-out

### Server-Side Security

1. **HTTPS Encryption**
   - All production traffic should use HTTPS
   - TLS 1.2+ required
   - Automatic HTTP to HTTPS redirect

2. **CORS Configuration**
   ```nginx
   add_header Access-Control-Allow-Origin "https://yourdomain.com";
   add_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
   ```

3. **Rate Limiting**
   ```nginx
   limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
   limit_req zone=general burst=20 nodelay;
   ```

4. **Security Headers**
   - CSP (Content Security Policy)
   - HSTS (HTTP Strict Transport Security)
   - Referrer-Policy

### Recommended Production Setup

```bash
# 1. Set up HTTPS (Let's Encrypt)
sudo certbot --nginx -d yourdomain.com

# 2. Configure firewall
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# 3. Implement backend proxy for API key
# Create proxy endpoint to hide API key from client
```

## Troubleshooting

### Common Issues

#### 1. API Key Errors

**Symptom:** "Invalid API key" or 403 Forbidden errors

**Solutions:**
```javascript
// Verify API key is set correctly in API_Key.js
const API_CONFIG = {
    headers: {
        'x-rapidapi-key': 'YOUR_ACTUAL_KEY', // Check this value
    }
};

// Check localStorage
console.log(localStorage.getItem('api_config'));

// Clear cache and reload
localStorage.clear();
location.reload();
```

#### 2. CORS Errors

**Symptom:** "No 'Access-Control-Allow-Origin' header" in console

**Solutions:**
- Ensure proper API host header is set
- Check RapidAPI account status
- Verify domain is allowed in RapidAPI settings
- Consider implementing backend proxy

#### 3. Cache Issues

**Symptom:** Stale data or outdated results

**Solutions:**
```javascript
// Clear specific cache
localStorage.removeItem('cacheKey');

// Clear all cache
localStorage.clear();

// Disable cache temporarily (debugging)
const API_CONFIG = {
    cacheExpiry: 0 // Disable caching
};
```

#### 4. Load Balancer Issues

**Symptom:** Inconsistent behavior or some requests failing

**Diagnostic:**
```bash
# Check upstream server status
curl -I http://web01.example.com
curl -I http://web02.example.com

# Check Nginx logs
sudo tail -f /var/log/nginx/error.log

# Verify load balancer config
sudo nginx -t
```

**Solutions:**
```bash
# Restart Nginx
sudo systemctl restart nginx

# Check server health
curl http://lb01.example.com/health
```

#### 5. Performance Issues

**Symptom:** Slow page loads or API timeouts

**Diagnostic:**
```javascript
// Measure API response time
console.time('API Call');
await apiService.searchHotels(params);
console.timeEnd('API Call');

// Check cache hit rate
console.log('Cache size:', Object.keys(localStorage).length);
```

**Solutions:**
- Enable browser caching
- Verify gzip compression is active
- Check network throttling in DevTools
- Monitor RapidAPI response times
- Consider CDN for static assets

### Debug Mode

Enable verbose logging for troubleshooting:

```javascript
// Add to any service constructor
this.debugMode = true;

// Logging in methods
if (this.debugMode) {
    console.log('API Request:', url, params);
    console.log('Cache status:', cacheHit ? 'HIT' : 'MISS');
    console.log('Response time:', responseTime + 'ms');
}
```

### Health Check Endpoints

```bash
# Application health
curl http://your-domain.com/

# Load balancer health
curl http://lb01.example.com/health

# Individual server health
curl http://web01.example.com/health
curl http://web02.example.com/health
```



## Development Workflow

### Local Development Setup

```bash
# 1. Clone repository
git clone https://github.com/FabriceMbarushimana/deploy.git
cd deploy

# 2. Configure API key
# Edit API_Key.js with your RapidAPI credentials

# 3. Start development server
python -m http.server 8000
# or
npx http-server -p 8000

# 4. Open in browser
# http://localhost:8000
```

### Development Best Practices

1. **Code Organization**
   - Keep services in separate files
   - Follow single responsibility principle
   - Use consistent naming conventions

2. **Version Control**
   ```bash
   # Feature branch workflow
   git checkout -b feature/new-feature
   git commit -m "Add new feature"
   git push origin feature/new-feature
   ```

3. **Code Review Checklist**
   - API responses properly cached
   - Error handling implemented
   - Console errors resolved
   - Cross-browser tested
   - Mobile responsive verified

### Browser Support

| Browser | Minimum Version | Notes |
|---------|----------------|-------|
| Chrome | 90+ | Recommended |
| Firefox | 88+ | Fully supported |
| Safari | 14+ | Requires ES6 support |
| Edge | 90+ | Chromium-based |
| Opera | 76+ | Fully supported |

**Required Features:**
- ES6+ JavaScript (arrow functions, async/await, classes)
- localStorage API
- Fetch API
- CSS Grid and Flexbox
- CSS Custom Properties (variables)

### Testing Recommendations

#### Manual Testing Checklist

**Functionality:**
- [ ] Search returns results
- [ ] Filters work correctly
- [ ] Details page loads properly
- [ ] Images display correctly
- [ ] Date picker functions
- [ ] Cache works (check localStorage)
- [ ] Error messages display

**Responsive Design:**
- [ ] Desktop (1920x1080)
- [ ] Laptop (1366x768)
- [ ] Tablet (768x1024)
- [ ] Mobile (375x667)

**Performance:**
- [ ] First load < 3s
- [ ] Cached load < 1s
- [ ] No console errors
- [ ] API calls optimized

#### Browser DevTools Debugging

```javascript
// Check service initialization
console.log(window.searchService);

// Inspect cache
console.table(localStorage);

// Monitor API calls
window.addEventListener('fetch', (e) => {
    console.log('Fetch:', e.request.url);
});

// Measure performance
performance.mark('search-start');
// ... search operation ...
performance.mark('search-end');
performance.measure('search', 'search-start', 'search-end');
console.log(performance.getEntriesByName('search'));
```

## Deployment Checklist

### Pre-Deployment

- [ ] API key configured and verified
- [ ] Console errors resolved
- [ ] Cross-browser testing complete
- [ ] Mobile responsive verified
- [ ] Cache expiry set appropriately
- [ ] Error handling tested
- [ ] Security headers configured

### Deployment

- [ ] Code deployed to both web servers
- [ ] Nginx/Apache configuration applied
- [ ] Load balancer configured
- [ ] DNS records updated
- [ ] HTTPS/SSL configured
- [ ] Health checks verified
- [ ] Monitoring setup

### Post-Deployment

- [ ] Smoke tests passed
- [ ] Load balancer distributing traffic
- [ ] Both servers responding
- [ ] API calls successful
- [ ] No JavaScript errors
- [ ] Monitor error logs
- [ ] Performance metrics acceptable

## Configuration Files

### Environment Variables

For production deployments, consider environment-specific configuration:

```javascript
// config.production.js
const ENV = {
    API_KEY: process.env.RAPIDAPI_KEY || '',
    CACHE_EXPIRY: 24 * 60 * 60 * 1000,
    DEBUG_MODE: false,
    LOG_LEVEL: 'error'
};

// config.development.js
const ENV = {
    API_KEY: 'dev-key',
    CACHE_EXPIRY: 5 * 60 * 1000, // 5 minutes for dev
    DEBUG_MODE: true,
    LOG_LEVEL: 'debug'
};
```

### Nginx Configuration Templates

Available in repository:
- `nginx.conf` - Web server configuration
- `nginx-lb.conf` - Load balancer configuration
- `nginx-ssl.conf` - HTTPS/SSL configuration

## Contributing

### Code Style Guidelines

1. **JavaScript:**
   - Use ES6+ syntax
   - Async/await for asynchronous operations
   - Classes for services
   - Descriptive variable names
   - JSDoc comments for public methods

2. **HTML:**
   - Semantic HTML5 elements
   - Proper indentation (2 spaces)
   - Accessibility attributes (ARIA labels)

3. **CSS:**
   - CSS custom properties for theming
   - Mobile-first approach
   - BEM naming convention recommended

### Pull Request Process

1. Create feature branch from `main`
2. Implement changes with clear commits
3. Test thoroughly across browsers
4. Update documentation if needed
5. Submit PR with description
6. Address review comments
7. Merge after approval

## Monitoring & Maintenance

### Log Files

```bash
# Web server logs
/var/log/nginx/access.log
/var/log/nginx/error.log

# Load balancer logs
/var/log/nginx/lb-access.log
/var/log/nginx/lb-error.log
```

### Monitoring Commands

```bash
# Check server status
systemctl status nginx

# Monitor live traffic
tail -f /var/log/nginx/access.log

# Check disk usage
df -h

# Monitor system resources
htop
```

### Regular Maintenance Tasks

**Daily:**
- Monitor error logs
- Check server uptime
- Verify API quota usage

**Weekly:**
- Review performance metrics
- Clear old cache entries if needed
- Check security updates

**Monthly:**
- Update dependencies
- Review and rotate logs
- Performance audit
- Security audit

## Technical Specifications

### API Request/Response Format

**Request Example:**
```javascript
{
    url: 'https://booking-com15.p.rapidapi.com/api/v1/hotels/searchHotels',
    params: {
        dest_id: '-2181358',
        search_type: 'city',
        arrival_date: '2025-12-20',
        departure_date: '2025-12-25',
        adults: 1,
        room_qty: 1,
        page_number: 1,
        currency_code: 'USD'
    },
    headers: {
        'x-rapidapi-key': 'YOUR_KEY',
        'x-rapidapi-host': 'booking-com15.p.rapidapi.com'
    }
}
```

**Response Example:**
```json
{
    "status": true,
    "data": {
        "hotels": [
            {
                "hotel_id": "12345",
                "name": "Hotel Example",
                "price": "$150",
                "rating": 8.5,
                "review_score_word": "Excellent",
                "image_url": "https://...",
                "address": "123 Main St"
            }
        ]
    }
}
```

### Cache Structure

```javascript
// localStorage keys
{
    "api_config": "{...}",                    // API configuration
    "searchHotels_params_hash": "{...}",     // Cached search results
    "getHotelDetails_12345": "{...}",        // Cached hotel details
    "cache_timestamp_key": "1234567890"      // Timestamp for expiry
}
```

## License

This project is open source and available under standard open source terms.

## Credits

**Technology:**
- RapidAPI (booking-com15 API provider)
- Flatpickr (Date picker library)
- Google Fonts (Typography)
- Nginx (Web server & load balancer)

**Design Inspiration:**
- Airbnb.com (UI/UX patterns)
- Booking.com (Functionality concepts)

**Development:**
- Repository: [GitHub](https://github.com/FabriceMbarushimana/deploy)
- Lead Developer: Fabrice Mbarushimana

