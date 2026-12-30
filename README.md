import React, { useState, useMemo } from 'react';
import { 
  Search, 
  ChevronRight, 
  ArrowLeft, 
  Building2, 
  CreditCard, 
  Smartphone, 
  Landmark, 
  FileText, 
  ShieldCheck, 
  Clock, 
  CheckCircle2, 
  AlertCircle,
  Wallet,
  Coins,
  FileKey
} from 'lucide-react';

// --- MOCK DATA ---
const bankData = [
  {
    id: 'accounts',
    title: 'Account Opening & Management',
    icon: Wallet,
    color: 'bg-blue-500',
    procedures: [
      {
        id: 'savings-acc',
        title: 'Open a Savings Account',
        description: 'Step-by-step guide to opening a standard savings bank account (Online & Offline).',
        time: '15-30 mins (Online) / 1-2 hours (Branch)',
        documents: [
          'Identity Proof (e.g., PAN Card)', 
          'Address Proof (e.g., Aadhaar, Passport, Voter ID)', 
          'Recent Passport Size Photographs (if visiting branch)'
        ],
        steps: [
          'Choose between online (Video KYC) or offline (Branch visit) account opening.',
          'Fill out the application form with your personal, contact, and nominee details.',
          'Submit or upload the required KYC documents.',
          'Complete the Video KYC process with a bank agent (if online) or submit physical copies at the branch.',
          'Make the initial deposit (if applicable based on account variant).',
          'Receive your account number, customer ID, and welcome kit (Debit card, cheque book via mail).'
        ],
        tips: ['Ensure your mobile number is linked to your Aadhaar for seamless online OTP verification.']
      },
      {
        id: 'address-change',
        title: 'Update Communication Address',
        description: 'How to change the registered address on your bank account.',
        time: '24-48 hours',
        documents: ['New Address Proof (Aadhaar, Utility Bill, Passport, Rent Agreement)'],
        steps: [
          'Log in to your Net Banking or Mobile Banking app.',
          'Navigate to "Service Requests" or "Profile Settings".',
          'Select "Update Address".',
          'Enter your new address details carefully.',
          'Upload a scanned copy or photo of your new valid address proof.',
          'Authenticate the request using an OTP sent to your registered mobile number.',
          'Wait for bank verification and confirmation SMS/Email.'
        ],
        tips: ['If you cannot do this online, you will need to visit your home branch and submit a physical application form along with a self-attested copy of the address proof.']
      }
    ]
  },
  {
    id: 'transfers',
    title: 'Fund Transfers (NEFT/RTGS/IMPS)',
    icon: Coins,
    color: 'bg-green-500',
    procedures: [
      {
        id: 'add-beneficiary',
        title: 'Add a New Beneficiary',
        description: 'Add a new payee to your account to transfer funds securely.',
        time: '30 mins (Cooling period applies)',
        documents: ['Beneficiary Account Number', 'Beneficiary IFSC Code', 'Beneficiary Name'],
        steps: [
          'Log in to Net Banking or your Mobile Banking app.',
          'Go to the "Fund Transfer" or "Payments" section.',
          'Select "Add Beneficiary" or "Add Payee".',
          'Select the account type (Same Bank or Other Bank).',
          'Enter the beneficiary\'s Name, Account Number, and IFSC code.',
          'Confirm the details and authenticate using the OTP sent to your registered mobile number.',
          'Wait for the mandatory cooling period (usually 30 mins to 4 hours) during which transfer limits apply.'
        ],
        tips: ['Always double-check the account number and IFSC code before saving. The bank does not verify the beneficiary name against the account number.']
      },
      {
        id: 'international-transfer',
        title: 'International Wire Transfer',
        description: 'Send money to an overseas bank account (Outward Remittance).',
        time: '1-3 Business Days',
        documents: ['Beneficiary SWIFT/BIC Code', 'Beneficiary Bank Address', 'Purpose of Remittance Code', 'A2 Form (if doing physically)'],
        steps: [
          'Log in to Net Banking and navigate to "Forex" or "International Funds Transfer".',
          'Add the international beneficiary by providing their SWIFT code, account/IBAN number, and address.',
          'Initiate the transfer and select the correct purpose code (e.g., Education, Maintenance of close relatives).',
          'Accept the exchange rate and applicable charges.',
          'Authenticate the transaction via OTP.',
          'Download the digital receipt/A2 form for your records.'
        ],
        tips: ['Ensure you are within your annual LRS (Liberalised Remittance Scheme) limit if applicable in your country.']
      }
    ]
  },
  {
    id: 'cards',
    title: 'Credit & Debit Cards',
    icon: CreditCard,
    color: 'bg-purple-500',
    procedures: [
      {
        id: 'block-card',
        title: 'Block a Lost/Stolen Card',
        description: 'Immediate steps to block your card to prevent unauthorized transactions.',
        time: 'Instant',
        documents: ['None (Requires Authentication)'],
        steps: [
          'Open your Mobile Banking App or Net Banking immediately.',
          'Go to "Card Services" or "Manage Cards".',
          'Select the compromised card and click "Block" or "Hotlist".',
          'Select the reason (Lost/Stolen) and confirm.',
          'Alternatively, call the bank\'s 24/7 toll-free emergency customer care number.',
          'Once blocked, request a replacement card if needed.'
        ],
        tips: ['This is a permanent action. A blocked card cannot be unblocked. You must order a new one.']
      },
      {
        id: 'apply-credit-card',
        title: 'Apply for a New Credit Card',
        description: 'Process to apply for a bank credit card.',
        time: '7-10 Business Days',
        documents: ['PAN Card', 'Last 3 months Salary Slips (if salaried)', 'Latest ITR (if self-employed)', 'Address Proof'],
        steps: [
          'Check your eligibility online on the bank\'s website or app.',
          'Select the credit card variant that suits your lifestyle (Rewards, Travel, Cashback).',
          'Fill out the online application form.',
          'Upload the requested income and KYC documents.',
          'A representative may call or visit for physical verification (if not fully digital).',
          'Wait for the credit team\'s approval.',
          'Upon approval, the card will be dispatched to your registered address.'
        ],
        tips: ['Having an existing relationship with the bank (like a salary account) often speeds up the approval process.']
      }
    ]
  },
  {
    id: 'loans',
    title: 'Loans & Mortgages',
    icon: Building2,
    color: 'bg-orange-500',
    procedures: [
      {
        id: 'personal-loan',
        title: 'Apply for a Personal Loan',
        description: 'Get an unsecured loan for personal use.',
        time: '24 hours - 3 Days',
        documents: ['Identity & Address Proof', 'Last 6 months Bank Statements', 'Salary Slips (3 months) / ITR'],
        steps: [
          'Check pre-approved offers in your Net Banking portal (funds can be disbursed instantly).',
          'If no pre-approved offer, apply online or visit a branch.',
          'Submit the loan application form specifying the amount and tenure.',
          'Submit/Upload income proof and bank statements.',
          'Bank assesses your credit score (CIBIL/Experian) and repayment capacity.',
          'Review and sign the loan agreement (e-sign for online).',
          'Funds are disbursed directly to your savings account.'
        ],
        tips: ['Avoid applying to multiple banks simultaneously as it can negatively impact your credit score.']
      }
    ]
  },
  {
    id: 'security',
    title: 'Security & KYC',
    icon: ShieldCheck,
    color: 'bg-red-500',
    procedures: [
      {
        id: 'update-kyc',
        title: 'Update KYC Details (Re-KYC)',
        description: 'Periodic update of your Know Your Customer (KYC) records as mandated by regulators.',
        time: '24-48 Hours',
        documents: ['Latest Photograph', 'Valid OVD (Officially Valid Document - Aadhaar, Passport, etc.)', 'PAN Card'],
        steps: [
          'If there is no change in your details, you can often submit a self-declaration via Net Banking or Mobile App under "Re-KYC".',
          'If details have changed, initiate a Video KYC session through the bank app (if supported).',
          'Keep your original PAN card and a blank white paper with a blue/black pen ready for Video KYC.',
          'Alternatively, download the KYC updation form, fill it, attach self-attested documents, and submit it at your home branch.'
        ],
        tips: ['Failure to update KYC when requested by the bank can result in a freeze on your account transactions.']
      }
    ]
  },
  {
    id: 'cheque',
    title: 'Cheque Services',
    icon: FileText,
    color: 'bg-teal-500',
    procedures: [
      {
        id: 'stop-cheque',
        title: 'Stop Payment of a Cheque',
        description: 'Halt the clearance of a cheque you have already issued.',
        time: 'Instant',
        documents: ['Cheque Number', 'Date of Issue', 'Amount', 'Payee Name'],
        steps: [
          'Log in to Net Banking or Mobile App immediately.',
          'Navigate to "Cheque Services" or "Service Requests".',
          'Select "Stop Cheque Payment".',
          'Enter the exact Cheque Number (or range of numbers) and the reason for stopping it.',
          'Confirm the request.',
          'Check your account statement to ensure the bank has applied the "Stop Payment" status.'
        ],
        tips: ['Banks usually charge a nominal fee for stopping a cheque payment. Ensure you do this before the cheque is presented for clearing.']
      }
    ]
  }
];

// --- COMPONENTS ---

export default function App() {
  const [currentView, setCurrentView] = useState('home'); // home, category, procedure, search
  const [selectedCategory, setSelectedCategory] = useState(null);
  const [selectedProcedure, setSelectedProcedure] = useState(null);
  const [searchQuery, setSearchQuery] = useState('');

  // Flatten all procedures for search
  const allProcedures = useMemo(() => {
    return bankData.flatMap(category => 
      category.procedures.map(proc => ({
        ...proc,
        categoryId: category.id,
        categoryTitle: category.title,
        categoryColor: category.color
      }))
    );
  }, []);

  const searchResults = useMemo(() => {
    if (!searchQuery.trim()) return [];
    const query = searchQuery.toLowerCase();
    return allProcedures.filter(proc => 
      proc.title.toLowerCase().includes(query) || 
      proc.description.toLowerCase().includes(query)
    );
  }, [searchQuery, allProcedures]);

  const handleSearch = (e) => {
    setSearchQuery(e.target.value);
    if (e.target.value.trim().length > 0) {
      setCurrentView('search');
    } else {
      setCurrentView('home');
    }
  };

  const navigateToHome = () => {
    setCurrentView('home');
    setSelectedCategory(null);
    setSelectedProcedure(null);
    setSearchQuery('');
  };

  const navigateToCategory = (category) => {
    setSelectedCategory(category);
    setCurrentView('category');
    setSearchQuery('');
  };

  const navigateToProcedure = (procedure, category) => {
    setSelectedProcedure(procedure);
    // If coming from search, we might not have the full category object selected
    if (!selectedCategory && category) {
      const fullCategory = bankData.find(c => c.id === category);
      setSelectedCategory(fullCategory);
    }
    setCurrentView('procedure');
  };

  const goBack = () => {
    if (currentView === 'procedure') {
      if (searchQuery) {
        setCurrentView('search');
      } else {
        setCurrentView('category');
      }
    } else if (currentView === 'category' || currentView === 'search') {
      navigateToHome();
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 font-sans text-slate-800 selection:bg-blue-200">
      
      {/* HEADER */}
      <header className="sticky top-0 z-10 bg-white border-b border-slate-200 shadow-sm">
        <div className="max-w-4xl mx-auto px-4 py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div className="flex items-center gap-2 cursor-pointer" onClick={navigateToHome}>
            <div className="bg-blue-600 p-2 rounded-lg text-white">
              <Landmark size={24} />
            </div>
            <h1 className="text-2xl font-bold text-slate-900 tracking-tight">BankGuide</h1>
          </div>
          
          <div className="relative w-full sm:w-80">
            <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
              <Search size={18} className="text-slate-400" />
            </div>
            <input
              type="text"
              placeholder="Search procedures (e.g., Block Card, Loan)..."
              value={searchQuery}
              onChange={handleSearch}
              className="w-full pl-10 pr-4 py-2 border border-slate-300 rounded-full bg-slate-100 focus:bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
            />
          </div>
        </div>
      </header>

      {/* MAIN CONTENT */}
      <main className="max-w-4xl mx-auto px-4 py-8">
        
        {/* Navigation Bar / Breadcrumbs */}
        {currentView !== 'home' && (
          <button 
            onClick={goBack}
            className="flex items-center gap-1 text-slate-500 hover:text-blue-600 font-medium mb-6 transition-colors"
          >
            <ArrowLeft size={20} />
            Back
          </button>
        )}

        {/* VIEW: HOME */}
        {currentView === 'home' && (
          <div className="animate-in fade-in slide-in-from-bottom-4 duration-500">
            <h2 className="text-3xl font-bold text-slate-900 mb-2">What do you need help with?</h2>
            <p className="text-slate-500 mb-8">Select a category below to view step-by-step banking guides.</p>
            
            <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
              {bankData.map((category) => {
                const Icon = category.icon;
                return (
                  <div 
                    key={category.id}
                    onClick={() => navigateToCategory(category)}
                    className="group bg-white p-6 rounded-2xl border border-slate-200 shadow-sm hover:shadow-md hover:border-blue-300 cursor-pointer transition-all flex flex-col items-start gap-4"
                  >
                    <div className={`${category.color} text-white p-3 rounded-xl group-hover:scale-110 transition-transform`}>
                      <Icon size={28} />
                    </div>
                    <div>
                      <h3 className="text-lg font-bold text-slate-900 group-hover:text-blue-700 transition-colors">{category.title}</h3>
                      <p className="text-sm text-slate-500 mt-1">{category.procedures.length} procedures</p>
                    </div>
                  </div>
                )
              })}
            </div>
          </div>
        )}

        {/* VIEW: SEARCH RESULTS */}
        {currentView === 'search' && (
          <div className="animate-in fade-in duration-300">
            <h2 className="text-2xl font-bold text-slate-900 mb-6">
              Search Results for "{searchQuery}"
            </h2>
            
            {searchResults.length === 0 ? (
              <div className="text-center py-12 bg-white rounded-2xl border border-slate-200 border-dashed">
                <Search size={48} className="mx-auto text-slate-300 mb-4" />
                <p className="text-lg text-slate-600 font-medium">No procedures found.</p>
                <p className="text-slate-400 mt-1">Try searching for generic terms like 'card', 'loan', or 'account'.</p>
              </div>
            ) : (
              <div className="space-y-3">
                {searchResults.map(proc => (
                  <div 
                    key={proc.id} 
                    onClick={() => navigateToProcedure(proc, proc.categoryId)}
                    className="bg-white p-5 rounded-xl border border-slate-200 shadow-sm hover:shadow-md hover:border-blue-300 cursor-pointer transition-all flex items-center justify-between group"
                  >
                    <div>
                      <span className="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1 block">
                        {proc.categoryTitle}
                      </span>
                      <h3 className="text-lg font-bold text-slate-900 group-hover:text-blue-700 transition-colors">
                        {proc.title}
                      </h3>
                      <p className="text-sm text-slate-600 mt-1 line-clamp-1">{proc.description}</p>
                    </div>
                    <ChevronRight className="text-slate-400 group-hover:text-blue-600 group-hover:translate-x-1 transition-all" />
                  </div>
                ))}
              </div>
            )}
          </div>
        )}

        {/* VIEW: CATEGORY */}
        {currentView === 'category' && selectedCategory && (
          <div className="animate-in fade-in slide-in-from-right-4 duration-300">
            <div className="flex items-center gap-4 mb-8">
              <div className={`${selectedCategory.color} text-white p-4 rounded-2xl`}>
                <selectedCategory.icon size={32} />
              </div>
              <div>
                <h2 className="text-3xl font-bold text-slate-900">{selectedCategory.title}</h2>
                <p className="text-slate-500 mt-1">Select a procedure to see details</p>
              </div>
            </div>

            <div className="space-y-4">
              {selectedCategory.procedures.map((proc) => (
                <div 
                  key={proc.id}
                  onClick={() => navigateToProcedure(proc, selectedCategory.id)}
                  className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm hover:shadow-md hover:border-blue-400 cursor-pointer transition-all group flex gap-4 items-center"
                >
                  <div className="flex-1">
                    <h3 className="text-xl font-bold text-slate-900 group-hover:text-blue-700 transition-colors">{proc.title}</h3>
                    <p className="text-slate-600 mt-1">{proc.description}</p>
                    <div className="flex items-center gap-2 mt-3 text-sm text-slate-500 font-medium">
                      <Clock size={16} />
                      <span>Est. Time: {proc.time}</span>
                    </div>
                  </div>
                  <div className="w-10 h-10 rounded-full bg-slate-50 group-hover:bg-blue-50 flex items-center justify-center transition-colors">
                    <ChevronRight className="text-slate-400 group-hover:text-blue-600" />
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* VIEW: PROCEDURE DETAILS */}
        {currentView === 'procedure' && selectedProcedure && (
          <div className="animate-in fade-in slide-in-from-right-4 duration-300 max-w-3xl mx-auto">
            
            <div className="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden mb-8">
              {/* Header */}
              <div className={`${selectedCategory?.color || 'bg-blue-600'} p-8 text-white`}>
                <div className="flex justify-between items-start">
                  <div>
                    <span className="bg-white/20 px-3 py-1 rounded-full text-sm font-medium backdrop-blur-sm mb-4 inline-block">
                      {selectedCategory?.title || 'Banking Guide'}
