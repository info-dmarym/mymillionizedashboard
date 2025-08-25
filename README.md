import { useState, useEffect } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInWithCustomToken, signInAnonymously } from 'firebase/auth';
import { getFirestore, doc, setDoc, collection, query, onSnapshot, orderBy } from 'firebase/firestore';

// --- Firebase Configuration & Initialization (Do not modify) ---
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const auth = getAuth(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : '';

// --- Main App Component ---
export default function App() {
    const [userId, setUserId] = useState(null);
    const [isAuthReady, setIsAuthReady] = useState(false);
    const [activeTab, setActiveTab] = useState('dashboard');
    const [message, setMessage] = useState(null);
    const [data, setData] = useState({
        revenue: 30000,
        cogs: 10000,
        totalCosts: 19500,
        marketingSpend: 5000,
        leads: 120,
        customers: 10,
        churned: 1,
        startCustomers: 150,
        recurring: 15000,
        referrals: 2,
        impressions: 50000,
        engagements: 1500,
        adSpend: 2500,
    });
    const [weeklyRecords, setWeeklyRecords] = useState([]);
    
    // --- Authentication & Firestore Setup ---
    useEffect(() => {
        if (!userId) return;
        const q = query(collection(db, `artifacts/${appId}/users/${userId}/kpi_weekly`));
        const unsubscribe = onSnapshot(q, (snapshot) => {
            const records = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
            records.sort((a, b) => new Date(b.weekStart) - new Date(a.weekStart));
            setWeeklyRecords(records);
        }, (error) => {
            console.error("Error fetching Firestore records:", error);
        });
        return () => unsubscribe();
    }, [userId]);

    useEffect(() => {
        const initializeAuth = async () => {
            try {
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }
                setUserId(auth.currentUser.uid);
            } catch (error) {
                console.error("Firebase auth error:", error);
            } finally {
                setIsAuthReady(true);
            }
        };
        initializeAuth();
    }, []);

    // --- Core Logic ---
    
    // Perform all KPI calculations based on current data state
    const calculated = {
        grossProfit: data.revenue - data.cogs,
        grossMargin: (data.revenue > 0) ? (data.revenue - data.cogs) / data.revenue * 100 : 0,
        netProfit: data.revenue - data.totalCosts,
        netMargin: (data.revenue > 0) ? (data.revenue - data.totalCosts) / data.revenue * 100 : 0,
        conversionRate: (data.leads > 0) ? (data.customers / data.leads) * 100 : 0,
        cac: (data.customers > 0) ? data.marketingSpend / data.customers : 0,
        retentionRate: (data.startCustomers > 0) ? ((data.startCustomers - data.churned) / data.startCustomers) * 100 : 0,
        roi: (data.totalCosts > 0) ? (data.revenue - data.totalCosts) / data.totalCosts * 100 : 0,
        recurringRevenuePercent: (data.revenue > 0) ? (data.recurring / data.revenue) * 100 : 0,
        engagementRate: (data.impressions > 0) ? (data.engagements / data.impressions) * 100 : 0,
        roas: (data.adSpend > 0) ? (data.revenue / data.adSpend) * 100 : 0,
    };
    
    // Calculate LTV
    const calculateLTV = () => {
        const arpu = (data.customers > 0) ? data.revenue / data.customers : 0;
        const churnRate = (data.startCustomers > 0) ? data.churned / data.startCustomers : 0;
        const customerLifespan = (churnRate > 0) ? 1 / churnRate : 0;
        return (arpu > 0 && customerLifespan > 0) ? arpu * customerLifespan : 0;
    };
    
    const ltv = calculateLTV();
    const ltvCacRatio = (calculated.cac > 0) ? ltv / calculated.cac : 0;

    // Function to calculate quarterly and yearly summaries
    const getAggregatedData = (records) => {
        const today = new Date();
        const startOfYear = new Date(today.getFullYear(), 0, 1);
        const startOfQuarter = new Date(today.getFullYear(), Math.floor(today.getMonth() / 3) * 3, 1);
    
        let quarterlyData = {
            revenue: 0,
            costs: 0,
            leads: 0,
            customers: 0
        };
        let yearlyData = {
            revenue: 0,
            costs: 0,
            leads: 0,
            customers: 0
        };
    
        records.forEach(record => {
            const recordDate = new Date(record.weekStart);
            if (recordDate >= startOfQuarter) {
                quarterlyData.revenue += record.revenue;
                quarterlyData.costs += record.totalCosts;
                quarterlyData.leads += record.leads;
                quarterlyData.customers += record.customers;
            }
            if (recordDate >= startOfYear) {
                yearlyData.revenue += record.revenue;
                yearlyData.costs += record.totalCosts;
                yearlyData.leads += record.leads;
                yearlyData.customers += record.customers;
            }
        });
    
        const calcQuarterlyProfit = quarterlyData.revenue - quarterlyData.costs;
        const calcYearlyProfit = yearlyData.revenue - yearlyData.costs;
    
        return {
            quarterly: {
                revenue: quarterlyData.revenue,
                profit: calcQuarterlyProfit,
                profitMargin: quarterlyData.revenue > 0 ? (calcQuarterlyProfit / quarterlyData.revenue) * 100 : 0
            },
            yearly: {
                revenue: yearlyData.revenue,
                profit: calcYearlyProfit,
                profitMargin: yearlyData.revenue > 0 ? (calcYearlyProfit / yearlyData.revenue) * 100 : 0
            }
        };
    };
    
    const aggregatedData = getAggregatedData(weeklyRecords);

    // Function to update insights based on calculations
    const getInsights = () => {
        let insight1 = "Based on current data, your business is performing well.";
        let insight2 = "The LTV:CAC ratio indicates that your marketing spend is highly effective.";
        let growthOpportunity = "Your customer referral count is high. Focus on a referral campaign to capitalize on this momentum.";

        if (calculated.netProfit < 0) {
            insight1 = "You are currently operating at a net loss. It's time to review your costs.";
        } else if (calculated.netProfit < 10000) {
            insight1 = "Your net profit is positive but slim. Consider ways to increase your profit margin.";
        }
        
        if (calculated.conversionRate < 10) {
            insight2 = "Your lead-to-close conversion rate is low. Optimize your sales process to convert more leads.";
        }

        if (data.referrals > 5) {
            growthOpportunity = "Referrals are strong. You should double down on a formalized customer referral program.";
        } else if (data.referrals === 0) {
            growthOpportunity = "You have no customer referrals this week. Start asking for testimonials and referrals to drive new business.";
        }

        return { insight1, insight2, growthOpportunity };
    };
    
    const insights = getInsights();

    // Handle form input changes
    const handleInputChange = (e) => {
        const { id, value } = e.target;
        setData(prev => ({
            ...prev,
            [id]: parseFloat(value) || 0
        }));
    };
    
    // Save data to Firestore
    const saveWeeklyData = async () => {
        if (!userId) {
            showMessage("Authentication in progress, please wait...", 'error');
            return;
        }
    
        // Use a unique ID for each week, e.g., week start date
        const weekStart = new Date().toISOString().split('T')[0];
        const docRef = doc(db, `artifacts/${appId}/users/${userId}/kpi_weekly`, weekStart);
        
        try {
            await setDoc(docRef, { ...data, weekStart, timestamp: new Date() });
            showMessage("Weekly data saved successfully!");
        } catch (e) {
            console.error("Error saving document: ", e);
            showMessage("Error saving data. Check the console for details.", 'error');
        }
    };
    
    // Function to show a temporary message box
    const showMessage = (text, type = 'success') => {
        setMessage({ text, type });
        setTimeout(() => setMessage(null), 3000);
    };

    // --- UI Components ---
    
    const renderDashboard = () => (
        <div id="dashboard-tab" className="tab-content">
            <h2 className="text-3xl sm:text-4xl text-[#0057FF] font-extrabold mb-6">High-Level Overview</h2>
            <div className="bg-gray-100 rounded-xl p-6 mb-8 border border-[#A1A1A1]">
                <h3 className="text-xl font-extrabold text-[#0A0A0A] mb-4">Live KPI Summary (This Week)</h3>
                <p className="text-sm text-gray-600 mb-4">This table auto-updates based on the data in the "Weekly Data Entry" tab.</p>
                <table className="w-full text-left table-auto">
                    <thead>
                        <tr className="bg-gray-200 text-gray-800 font-bold text-sm">
                            <th className="p-2 sm:p-3 rounded-tl-lg">Metric</th>
                            <th className="p-2 sm:p-3">Value</th>
                            <th className="p-2 sm:p-3 rounded-tr-lg">Color-Coded Status</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Total Revenue</td>
                            <td className="p-2 sm:p-3 font-semibold">${data.revenue.toLocaleString()}</td>
                            <td className="p-2 sm:p-3">
                                <span className={`p-1 rounded-full text-xs font-bold text-white ${data.revenue > 35000 ? 'bg-green-600' : data.revenue > 25000 ? 'bg-yellow-400 text-gray-800' : 'bg-red-600'}`}>
                                    {data.revenue > 35000 ? 'Good' : data.revenue > 25000 ? 'Amber' : 'Red'}
                                </span>
                            </td>
                        </tr>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Net Profit Margin</td>
                            <td className="p-2 sm:p-3 font-semibold">{calculated.netMargin.toFixed(1)}%</td>
                            <td className="p-2 sm:p-3">
                                <span className={`p-1 rounded-full text-xs font-bold text-white ${calculated.netMargin > 30 ? 'bg-green-600' : calculated.netMargin >= 10 ? 'bg-yellow-400 text-gray-800' : 'bg-red-600'}`}>
                                    {calculated.netMargin > 30 ? 'Good' : calculated.netMargin >= 10 ? 'Amber' : 'Red'}
                                </span>
                            </td>
                        </tr>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">LTV:CAC Ratio</td>
                            <td className="p-2 sm:p-3 font-semibold">{ltvCacRatio.toFixed(1)}:1</td>
                            <td className="p-2 sm:p-3">
                                <span className={`p-1 rounded-full text-xs font-bold text-white ${ltvCacRatio > 3 ? 'bg-green-600' : ltvCacRatio >= 1 ? 'bg-yellow-400 text-gray-800' : 'bg-red-600'}`}>
                                    {ltvCacRatio > 3 ? 'Excellent' : ltvCacRatio >= 1 ? 'Amber' : 'Red'}
                                </span>
                            </td>
                        </tr>
                        <tr className="hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Retention Rate</td>
                            <td className="p-2 sm:p-3 font-semibold">{calculated.retentionRate.toFixed(1)}%</td>
                            <td className="p-2 sm:p-3">
                                <span className={`p-1 rounded-full text-xs font-bold text-white ${calculated.retentionRate > 90 ? 'bg-green-600' : calculated.retentionRate > 70 ? 'bg-yellow-400 text-gray-800' : 'bg-red-600'}`}>
                                    {calculated.retentionRate > 90 ? 'Strong' : calculated.retentionRate > 70 ? 'Amber' : 'Red'}
                                </span>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div className="grid md:grid-cols-2 gap-6">
                <div className="p-6 bg-gray-100 rounded-xl border border-[#A1A1A1]">
                    <h3 className="text-xl font-extrabold text-[#0A0A0A] mb-2">Key Insights</h3>
                    <p className="text-sm text-gray-700">Insights generated from your data.</p>
                    <ul className="list-disc list-inside text-sm text-gray-700 space-y-1 mt-4">
                        <li>{insights.insight1}</li>
                        <li>{insights.insight2}</li>
                    </ul>
                </div>
                <div className="p-6 bg-gray-100 rounded-xl border border-[#A1A1A1]">
                    <h3 className="text-xl font-extrabold text-[#0A0A0A] mb-2">Growth Opportunities</h3>
                    <p className="text-sm text-gray-700">Areas for expansion and new initiatives, highlighted by Strategic Krypton Green.</p>
                    <div className="mt-4 p-4 rounded-lg bg-[#00A86B] text-[#FFFFFF] font-bold text-sm">
                        <p>{insights.growthOpportunity}</p>
                    </div>
                </div>
            </div>
            
            <div className="bg-gray-100 rounded-xl p-6 mt-8 border border-[#A1A1A1]">
                <h3 className="text-xl font-extrabold text-[#0057FF] mb-4">Quarterly & Yearly Performance</h3>
                <div className="grid md:grid-cols-2 gap-6">
                    <div className="p-4 bg-gray-200 rounded-xl">
                        <h4 className="font-bold text-gray-800 text-lg mb-2">This Quarter</h4>
                        <p className="text-sm text-gray-700">Total Revenue: <span className="font-bold text-[#0A0A0A]">${aggregatedData.quarterly.revenue.toLocaleString()}</span></p>
                        <p className="text-sm text-gray-700">Net Profit: <span className="font-bold text-[#0A0A0A]">${aggregatedData.quarterly.profit.toLocaleString()}</span></p>
                        <p className="text-sm text-gray-700">Net Profit Margin: <span className="font-bold text-[#00A86B]">{aggregatedData.quarterly.profitMargin.toFixed(1)}%</span></p>
                    </div>
                    <div className="p-4 bg-gray-200 rounded-xl">
                        <h4 className="font-bold text-gray-800 text-lg mb-2">This Year</h4>
                        <p className="text-sm text-gray-700">Total Revenue: <span className="font-bold text-[#0A0A0A]">${aggregatedData.yearly.revenue.toLocaleString()}</span></p>
                        <p className="text-sm text-gray-700">Net Profit: <span className="font-bold text-[#0A0A0A]">${aggregatedData.yearly.profit.toLocaleString()}</span></p>
                        <p className="text-sm text-gray-700">Net Profit Margin: <span className="font-bold text-[#00A86B]">{aggregatedData.yearly.profitMargin.toFixed(1)}%</span></p>
                    </div>
                </div>
            </div>
        </div>
    );

    const renderWeeklyDataEntry = () => (
        <div id="weekly-data-tab" className="tab-content">
            <h2 className="text-3xl sm:text-4xl text-[#0057FF] font-extrabold mb-6">Weekly Data Entry</h2>
            <div className="bg-gray-100 rounded-xl p-6 border border-[#A1A1A1]">
                <p className="text-gray-600 mb-6">Enter your weekly data here. The dashboard and other sheets will update automatically.</p>
                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="revenue">Weekly Revenue ($)</label>
                        <input type="number" id="revenue" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.revenue} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="cogs">Cost of Services ($)</label>
                        <input type="number" id="cogs" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.cogs} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="totalCosts">Total Weekly Costs ($)</label>
                        <input type="number" id="totalCosts" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.totalCosts} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="marketingSpend">Marketing Spend ($)</label>
                        <input type="number" id="marketingSpend" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.marketingSpend} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="leads">Total New Leads</label>
                        <input type="number" id="leads" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.leads} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="customers">New Customers</label>
                        <input type="number" id="customers" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.customers} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="churned">Customers Churned</label>
                        <input type="number" id="churned" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.churned} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="startCustomers">Customers at Start of Week</label>
                        <input type="number" id="startCustomers" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.startCustomers} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="recurring">Recurring Revenue ($)</label>
                        <input type="number" id="recurring" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.recurring} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="referrals">Referral Customers</label>
                        <input type="number" id="referrals" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.referrals} onChange={handleInputChange} />
                    </div>
                    <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="impressions">Impressions</label>
                        <input type="number" id="impressions" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.impressions} onChange={handleInputChange} />
                    </div>
                     <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="engagements">Engagements</label>
                        <input type="number" id="engagements" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.engagements} onChange={handleInputChange} />
                    </div>
                     <div>
                        <label className="block text-sm font-semibold text-gray-800 mb-1" htmlFor="adSpend">Ad Spend ($)</label>
                        <input type="number" id="adSpend" className="w-full p-2 border border-gray-300 rounded-lg focus:ring-[#0057FF] focus:border-[#0057FF]" value={data.adSpend} onChange={handleInputChange} />
                    </div>
                </div>
                <button 
                    onClick={saveWeeklyData} 
                    className="mt-6 w-full sm:w-auto px-6 py-3 rounded-xl bg-[#E65100] hover:bg-[#D72638] text-white font-extrabold"
                >
                    Save This Week's Data
                </button>

                {/* Historical data table */}
                <h3 className="text-xl font-extrabold text-[#0057FF] mt-8 mb-4">Historical Weekly Records</h3>
                <div className="overflow-x-auto bg-white rounded-xl border border-[#A1A1A1]">
                    <table className="w-full text-left table-auto">
                        <thead>
                            <tr className="bg-gray-200 text-gray-800 font-bold text-sm">
                                <th className="p-2 sm:p-3">Week Start</th>
                                <th className="p-2 sm:p-3">Revenue</th>
                                <th className="p-2 sm:p-3">Net Profit</th>
                                <th className="p-2 sm:p-3">LTV:CAC</th>
                                <th className="p-2 sm:p-3">Conversion Rate</th>
                                <th className="p-2 sm:p-3">Engagement Rate</th>
                            </tr>
                        </thead>
                        <tbody>
                            {isAuthReady && weeklyRecords.length > 0 ? weeklyRecords.map(record => {
                                // Recalculate based on historical record
                                const recordLtv = (record.customers > 0 && record.startCustomers > 0 && record.churned > 0) ? (record.revenue / record.customers) * (record.startCustomers / record.churned) : 0;
                                const recordLtvCacRatio = (record.marketingSpend > 0) ? recordLtv / (record.marketingSpend / record.customers) : 0;
                                const recordNetProfit = record.revenue - record.totalCosts;
                                const recordConversionRate = (record.leads > 0) ? (record.customers / record.leads) * 100 : 0;
                                const recordEngagementRate = (record.impressions > 0) ? (record.engagements / record.impressions) * 100 : 0;
                                return (
                                    <tr key={record.id} className="border-b border-gray-300 hover:bg-gray-50">
                                        <td className="p-2 sm:p-3 text-sm">{record.weekStart}</td>
                                        <td className="p-2 sm:p-3 text-sm">${record.revenue.toLocaleString()}</td>
                                        <td className="p-2 sm:p-3 text-sm">${recordNetProfit.toLocaleString()}</td>
                                        <td className="p-2 sm:p-3 text-sm">{recordLtvCacRatio.toFixed(1)}:1</td>
                                        <td className="p-2 sm:p-3 text-sm">{recordConversionRate.toFixed(1)}%</td>
                                        <td className="p-2 sm:p-3 text-sm">{recordEngagementRate.toFixed(1)}%</td>
                                    </tr>
                                )
                            }) : (
                                <tr>
                                    <td colSpan="6" className="p-4 text-center text-gray-500">
                                        {isAuthReady ? "No weekly data saved yet." : "Loading historical data..."}
                                    </td>
                                </tr>
                            )}
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    );
    
    const renderProfitability = () => (
        <div id="profitability-tab" className="tab-content">
            <h2 className="text-3xl sm:text-4xl text-[#0057FF] font-extrabold mb-6">Profitability Analysis</h2>
            <div className="bg-gray-100 rounded-xl p-6 border border-[#A1A1A1] mb-8">
                <table className="w-full text-left table-auto">
                    <thead>
                        <tr className="bg-gray-200 text-gray-800 font-bold text-sm">
                            <th className="p-2 sm:p-3 rounded-tl-lg">Metric</th>
                            <th className="p-2 sm:p-3">Value</th>
                            <th className="p-2 sm:p-3 rounded-tr-lg">Margin</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Gross Profit</td>
                            <td className="p-2 sm:p-3 font-semibold">${calculated.grossProfit.toLocaleString()}</td>
                            <td className="p-2 sm:p-3">{calculated.grossMargin.toFixed(1)}%</td>
                        </tr>
                        <tr className="hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Net Profit</td>
                            <td className="p-2 sm:p-3 font-semibold">${calculated.netProfit.toLocaleString()}</td>
                            <td className="p-2 sm:p-3">{calculated.netMargin.toFixed(1)}%</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            
            <div className="grid md:grid-cols-2 gap-6">
                <div className="p-6 rounded-xl bg-white border border-[#A1A1A1]">
                    <h3 className="text-xl font-extrabold text-[#0A0A0A] mb-2">Profit Breakdown</h3>
                    <p className="text-sm text-gray-700">Detailed look at your profit calculation.</p>
                    <ul className="list-disc list-inside text-sm text-gray-700 space-y-2 mt-4">
                        <li>Revenue: ${data.revenue.toLocaleString()}</li>
                        <li>Cost of Services: ${data.cogs.toLocaleString()}</li>
                        <li>Total Costs: ${data.totalCosts.toLocaleString()}</li>
                    </ul>
                </div>
                <div className="p-6 rounded-xl bg-white border border-[#A1A1A1]">
                    <h3 className="text-xl font-extrabold text-[#0A0A0A] mb-2">Key Drivers</h3>
                    <div className="mt-4 p-4 rounded-lg bg-[#E65100] text-[#FFFFFF] font-bold text-sm">
                        <p>To improve profitability, focus on minimizing costs and increasing revenue.</p>
                    </div>
                </div>
            </div>
        </div>
    );
    
    const renderMarketing = () => (
        <div id="marketing-attribution-tab" className="tab-content">
            <h2 className="text-3xl sm:text-4xl text-[#0057FF] font-extrabold mb-6">Marketing Attribution & ROI</h2>
            <div className="bg-gray-100 rounded-xl p-6 border border-[#A1A1A1] mb-8">
                <table className="w-full text-left table-auto">
                    <thead>
                        <tr className="bg-gray-200 text-gray-800 font-bold text-sm">
                            <th className="p-2 sm:p-3 rounded-tl-lg">Metric</th>
                            <th className="p-2 sm:p-3">Value</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Ad Spend</td>
                            <td className="p-2 sm:p-3 font-semibold">${data.adSpend.toLocaleString()}</td>
                        </tr>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Return on Ad Spend (ROAS)</td>
                            <td className="p-2 sm:p-3 font-semibold">{calculated.roas.toFixed(1)}%</td>
                        </tr>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Customer Acquisition Cost (CAC)</td>
                            <td className="p-2 sm:p-3 font-semibold">${calculated.cac.toFixed(2)}</td>
                        </tr>
                         <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Customer Lifetime Value (LTV)</td>
                            <td className="p-2 sm:p-3 font-semibold">{ltv.toFixed(2)}</td>
                        </tr>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                            <td className="p-2 sm:p-3">LTV:CAC Ratio</td>
                            <td className="p-2 sm:p-3 font-semibold">{ltvCacRatio.toFixed(1)}:1</td>
                        </tr>
                        <tr className="border-b border-gray-300 hover:bg-gray-50">
                             <td className="p-2 sm:p-3">Engagement Rate</td>
                             <td className="p-2 sm:p-3 font-semibold">{calculated.engagementRate.toFixed(1)}%</td>
                        </tr>
                        <tr className="hover:bg-gray-50">
                            <td className="p-2 sm:p-3">Recurring Revenue %</td>
                            <td className="p-2 sm:p-3 font-semibold">{calculated.recurringRevenuePercent.toFixed(1)}%</td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div className="p-6 rounded-xl bg-white border border-[#A1A1A1]">
                <h3 className="text-xl font-extrabold text-[#0A0A0A] mb-2">ROI & Referrals</h3>
                <div className="mt-4 p-4 rounded-lg bg-[#E65100] text-[#FFFFFF] font-bold text-sm">
                    <p>ROI is at: {calculated.roi.toFixed(1)}%</p>
                </div>
                <div className="mt-4 p-4 rounded-lg bg-[#00A86B] text-[#FFFFFF] font-bold text-sm">
                    <p>Total referrals this week: {data.referrals.toLocaleString()}</p>
                </div>
            </div>
        </div>
    );
    
    return (
        <div className="bg-[#0A0A0A] p-6 sm:p-10 min-h-screen">
            <div className="max-w-7xl mx-auto rounded-xl shadow-2xl overflow-hidden border-2 border-[#A1A1A1] bg-[#FFFFFF] text-[#0A0A0A]">
                <header className="p-6 sm:p-8 bg-[#0A0A0A] flex flex-col sm:flex-row justify-between items-center border-b border-[#A1A1A1]">
                    <h1 className="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-[#0057FF]" style={{ fontFamily: 'Abril Fatface, serif' }}>
                        My Millionize KPI Dashboard
                    </h1>
                    {userId && (
                        <div className="text-sm sm:text-base text-white mt-4 sm:mt-0 font-light text-center">
                            User ID: {userId}
                        </div>
                    )}
                </header>
                <nav className="flex overflow-x-auto bg-[#0A0A0A] border-b border-[#A1A1A1]">
                    <button 
                        className={`tab-btn px-4 py-3 sm:px-6 text-sm sm:text-base font-bold text-[#FFFFFF] hover:bg-[#0057FF] transition-colors ${activeTab === 'dashboard' ? 'bg-[#0057FF]' : ''}`}
                        onClick={() => setActiveTab('dashboard')}
                    >
                        Dashboard
                    </button>
                    <button 
                        className={`tab-btn px-4 py-3 sm:px-6 text-sm sm:text-base font-bold text-[#FFFFFF] hover:bg-[#0057FF] transition-colors ${activeTab === 'weekly-data' ? 'bg-[#0057FF]' : ''}`}
                        onClick={() => setActiveTab('weekly-data')}
                    >
                        Weekly Data Entry
                    </button>
                    <button 
                        className={`tab-btn px-4 py-3 sm:px-6 text-sm sm:text-base font-bold text-[#FFFFFF] hover:bg-[#0057FF] transition-colors ${activeTab === 'profitability' ? 'bg-[#0057FF]' : ''}`}
                        onClick={() => setActiveTab('profitability')}
                    >
                        Profitability
                    </button>
                    <button 
                        className={`tab-btn px-4 py-3 sm:px-6 text-sm sm:text-base font-bold text-[#FFFFFF] hover:bg-[#0057FF] transition-colors ${activeTab === 'marketing-attribution' ? 'bg-[#0057FF]' : ''}`}
                        onClick={() => setActiveTab('marketing-attribution')}
                    >
                        Marketing
                    </button>
                </nav>
                <main className="p-4 sm:p-6 lg:p-10">
                    {message && (
                        <div className={`mb-4 p-4 rounded-lg text-sm font-semibold ${message.type === 'success' ? 'bg-green-100 text-green-800 border-green-300' : 'bg-red-100 text-red-800 border-red-300'}`}>
                            {message.text}
                        </div>
                    )}
                    {activeTab === 'dashboard' && renderDashboard()}
                    {activeTab === 'weekly-data' && renderWeeklyDataEntry()}
                    {activeTab === 'profitability' && renderProfitability()}
                    {activeTab === 'marketing-attribution' && renderMarketing()}
                </main>
            </div>
        </div>
    );
}
