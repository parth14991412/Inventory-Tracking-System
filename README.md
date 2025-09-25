# ITS - Inventory Tracking System

A comprehensive package management system that eliminates human errors in packaging operations through barcode-based tracking. The system manages a hierarchical packaging structure: **Items → Polybags → Small Boxes → Big Boxes**, with each level tracked using unique barcodes.

## 🚀 Features

### Core Functionality
- **Hierarchical Packaging Management**: Track items through multiple packaging levels
- **Barcode Generation & Scanning**: Unique barcodes for each packaging entity
- **Real-time Tracking**: Monitor packaging progress in real-time
- **Excel Integration**: Import packaging specifications from Excel sheets
- **Order Management**: Complete order lifecycle management
- **Customer Management**: Maintain customer database and details
- **Parts Management**: Track individual parts and components

### Key Components
- **Polybags**: Individual item packaging with quantity tracking
- **Small Boxes**: Contain multiple polybags with specific configurations
- **Big Boxes**: Final packaging containing multiple small boxes
- **Barcode System**: Unique identifiers for each packaging level
- **Progress Tracking**: Real-time status updates for each entity

## 🏗️ Architecture

### Frontend (React.js)
- **Material-UI**: Modern, responsive user interface
- **React Router**: Single-page application navigation
- **Axios**: HTTP client for API communication
- **Barcode Generation**: React-barcode for barcode creation
- **Excel Processing**: XLSX-populate for Excel file handling

### Backend (Node.js + Express)
- **RESTful API**: Clean API endpoints for all operations
- **MongoDB**: NoSQL database for flexible data storage
- **Mongoose**: ODM for MongoDB operations
- **CORS**: Cross-origin resource sharing support

### Database Schema
```
Order
├── Customer Information
├── Big Boxes
│   ├── Small Boxes
│   │   └── Products (Polybags)
│   └── Weight & Tracking Info
└── Barcode Management
```

## 📦 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB Atlas account (or local MongoDB)
- Git

### Backend Setup
```bash
cd ITS-Server
npm install
```

Create a `.env` file in the server directory:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

Start the server:
```bash
npm run server
```

### Frontend Setup
```bash
cd ITS-Frontend
npm install
```

Start the development server:
```bash
npm start
```

## 🔧 Configuration

### Database Configuration
Update the MongoDB connection string in `ITS-Server/server.js`:
```javascript
const uri = "mongodb+srv://username:password@cluster.mongodb.net/database";
```

### API Configuration
Update the base URL in `ITS-Frontend/src/Components/config.js`:
```javascript
export default {
    baseUrl: "http://localhost:5000"
};
```

## 📱 Usage

### 1. Creating Orders
- Navigate to "New Order" section
- Fill in customer details
- Upload Excel file with packaging specifications
- System generates unique barcodes for each entity

### 2. Tracking Progress
- Use "Track Order" to scan barcodes
- System verifies and logs packaging completion
- Real-time progress updates

### 3. Viewing Orders
- Access "View Orders" for order management
- Monitor packaging status
- Generate reports and analytics

### 4. Box Management
- View detailed box configurations
- Track individual box status
- Manage packaging hierarchy

## 🎯 Key Workflows

### Order Creation Workflow
1. **Customer Setup**: Add customer information
2. **Excel Upload**: Import packaging specifications
3. **Barcode Generation**: System creates unique barcodes
4. **Order Confirmation**: Review and confirm order details

### Packaging Workflow
1. **Item Packing**: Pack items into polybags
2. **Polybag Scanning**: Scan polybag barcode to verify
3. **Small Box Packing**: Pack polybags into small boxes
4. **Small Box Scanning**: Scan small box barcode
5. **Big Box Packing**: Pack small boxes into big boxes
6. **Final Verification**: Complete order tracking

## 🛠️ API Endpoints

### Orders
- `GET /orders` - Get all orders
- `GET /orders/:id` - Get specific order
- `POST /orders` - Create new order
- `PUT /orders/:id` - Update order
- `GET /orders/barcode/:barcode` - Get order by barcode

### Customers
- `GET /customers` - Get all customers
- `POST /customers` - Add new customer
- `PUT /customers/:id` - Update customer

### Parts
- `GET /parts` - Get all parts
- `POST /parts` - Add new part
- `PUT /parts/:id` - Update part

## 📊 Database Models

### Order Model
```javascript
{
  customerId: String,
  customerName: String,
  totalWeight: Number,
  issuedOn: Date,
  barCode: String,
  poNo: String,
  bigBoxes: [BigBox]
}
```

### Big Box Model
```javascript
{
  name: String,
  barCode: String,
  boxNo: Number,
  bbWeight: Number,
  smallBoxes: [SmallBox]
}
```

### Small Box Model
```javascript
{
  name: String,
  barCode: String,
  boxNo: Number,
  products: [Product]
}
```

### Product Model
```javascript
{
  name: String,
  barCodes: [String],
  noOfPolybags: Number,
  quantityPerBag: Number,
  partNo: String
}
```

## 🚀 Deployment

### Production Build
```bash
# Frontend
cd ITS-Frontend
npm run build

# Backend
cd ITS-Server
npm run create-exe
```

### Environment Variables
Set up the following environment variables for production:
- `NODE_ENV=production`
- `MONGODB_URI=your_production_mongodb_uri`
- `PORT=your_production_port`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Parth** - *Initial work* - [GitHub Profile]

## 🙏 Acknowledgments

- Material-UI for the excellent component library
- MongoDB for flexible data storage
- React community for continuous support

## 📞 Support

For support and questions, please contact the development team or create an issue in the repository.

---

**Note**: This system is designed for production use in packaging and inventory management environments. Ensure proper testing before deploying to production environments.
