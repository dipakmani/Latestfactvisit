import pandas as pd
import numpy as np
from faker import Faker
import random
from datetime import timedelta

fake = Faker()

# -----------------------------
# Configuration
# -----------------------------
num_records_fact = 500_000
num_records_dim = 500

# -----------------------------
# Generate Dimension Tables (with 4-6 attributes each)
# -----------------------------

# 1. Dim_Patient
Dim_Patient = pd.DataFrame({
    'P_PatientID': range(1, num_records_dim+1),
    'Patient_FullName': [fake.name() for _ in range(num_records_dim)],
    'Patient_Gender': [random.choice(['Male','Female']) for _ in range(num_records_dim)],
    'Patient_DOB': [fake.date_of_birth(minimum_age=0, maximum_age=90) for _ in range(num_records_dim)],
    'Patient_City': [fake.city() for _ in range(num_records_dim)],
    'Patient_State': [fake.state() for _ in range(num_records_dim)],
    'Patient_Country': [fake.country() for _ in range(num_records_dim)],
    'Patient_PostalCode': [fake.postcode() for _ in range(num_records_dim)],
    'Patient_BloodGroup': [random.choice(['A+','A-','B+','B-','AB+','O+','O-']) for _ in range(num_records_dim)]
})

# 2. Dim_Doctor
Dim_Doctor = pd.DataFrame({
    'D_DoctorID': range(1, num_records_dim+1),
    'DoctorFullName': [fake.name() for _ in range(num_records_dim)],
    'Doctor_YearsExperience': [random.randint(1,40) for _ in range(num_records_dim)],
    'Doctor_Specialization': [random.choice(['Cardiology','Neurology','Orthopedics','General']) for _ in range(num_records_dim)],
    'Doctor_Email': [fake.email() for _ in range(num_records_dim)],
    'Doctor_ShiftType': [random.choice(['Morning','Evening','Night']) for _ in range(num_records_dim)]
})

# 3. Dim_Hospital
Dim_Hospital = pd.DataFrame({
    'H_HospitalID': range(1, num_records_dim+1),
    'Hospital_ProviderName': [fake.company() for _ in range(num_records_dim)],
    'Hospital_Type': [random.choice(['General','Specialty','Teaching']) for _ in range(num_records_dim)],
    'Bed_Capacity': [random.randint(50,500) for _ in range(num_records_dim)],
    'Hospital_Address': [fake.address() for _ in range(num_records_dim)],
    'Hospital_State': [fake.state() for _ in range(num_records_dim)],
    'Hospital_City': [fake.city() for _ in range(num_records_dim)],
    'Hospital_Country': [fake.country() for _ in range(num_records_dim)],
    'Hospital_PostalCode': [fake.postcode() for _ in range(num_records_dim)]
})

# 4. Dim_Department
Dim_Department = pd.DataFrame({
    'Dept_DepartmentID': range(1, num_records_dim+1),
    'DepartmentName': [random.choice(['Surgery','Cardiology','Neurology','Orthopedics']) for _ in range(num_records_dim)],
    'Department_Speciality': [random.choice(['General','Critical Care','Emergency']) for _ in range(num_records_dim)],
    'Department_Referral': [fake.word().title() for _ in range(num_records_dim)],
    'Department_Floor': [random.randint(1,10) for _ in range(num_records_dim)]
})

# 5. Dim_Insurance
Dim_Insurance = pd.DataFrame({
    'I_InsuranceProviderID': range(1, num_records_dim+1),
    'InsuranceProviderName': [fake.company() for _ in range(num_records_dim)],
    'InsurancePlanType': [random.choice(['Basic','Premium','Gold','Silver']) for _ in range(num_records_dim)],
    'Coverage_Percentage': [random.randint(50,100) for _ in range(num_records_dim)],
    'Insurance_Email': [fake.email() for _ in range(num_records_dim)]
})

# 6. Dim_Date
Dim_Date = pd.DataFrame({
    'D_DateID': range(1, num_records_dim+1),
    'Full_Date': [fake.date_between(start_date='-5y', end_date='today') for _ in range(num_records_dim)],
    'Day': [random.randint(1,31) for _ in range(num_records_dim)],
    'Month': [random.randint(1,12) for _ in range(num_records_dim)],
    'Year': [random.randint(2018,2025) for _ in range(num_records_dim)],
    'Weekday': [random.choice(['Mon','Tue','Wed','Thu','Fri','Sat','Sun']) for _ in range(num_records_dim)]
})

# 7. Dim_PaymentMethod
Dim_Payment = pd.DataFrame({
    'PM_PaymentID': range(1, num_records_dim+1),
    'Payment_Method': [random.choice(['Cash','Credit Card','Insurance','UPI']) for _ in range(num_records_dim)],
    'Bank': [fake.company() for _ in range(num_records_dim)],
    'AccountNumber': [fake.bothify(text='##########') for _ in range(num_records_dim)],
    'TransactionFee': [random.randint(0,100) for _ in range(num_records_dim)]
})

# 8. Dim_Room
Dim_Room = pd.DataFrame({
    'R_RoomID': range(1, num_records_dim+1),
    'RoomNumber': [random.randint(100,500) for _ in range(num_records_dim)],
    'RoomType': [random.choice(['ICU','General','Private']) for _ in range(num_records_dim)],
    'BedType': [random.choice(['Single','Double','Bunk']) for _ in range(num_records_dim)],
    'Floor': [random.randint(1,10) for _ in range(num_records_dim)]
})

# 9. Dim_DoctorDepartment (relationship)
Dim_DoctorDept = pd.DataFrame({
    'DD_DoctorDeptID': range(1, num_records_dim+1),
    'DoctorID': [random.randint(1,num_records_dim) for _ in range(num_records_dim)],
    'DepartmentID': [random.randint(1,num_records_dim) for _ in range(num_records_dim)],
    'DeptRole': [random.choice(['Head','Resident','Consultant']) for _ in range(num_records_dim)]
})

# 10. Dim_VisitType
Dim_VisitType = pd.DataFrame({
    'VT_VisitTypeID': range(1, num_records_dim+1),
    'VisitType': [random.choice(['Emergency','Routine','Follow-up']) for _ in range(num_records_dim)],
    'Priority': [random.choice(['High','Medium','Low']) for _ in range(num_records_dim)],
    'Remarks': [fake.sentence() for _ in range(num_records_dim)]
})

# -----------------------------
# Generate Fact_Visits Table
# -----------------------------
Fact_Visits = pd.DataFrame({
    'VisitID': range(1, num_records_fact+1),
    'P_PatientID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'D_DoctorID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'H_HospitalID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'Dept_DepartmentID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'I_InsuranceProviderID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'D_DateID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'PM_PaymentID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'R_RoomID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'DD_DoctorDeptID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'VT_VisitTypeID': np.random.randint(1, num_records_dim+1, num_records_fact),
    'Admission_Date': [fake.date_between(start_date='-5y', end_date='today') for _ in range(num_records_fact)],
    'Discharge_Date': [fake.date_between(start_date='-5y', end_date='today') for _ in range(num_records_fact)],
    'Patient_SatisfactionScore': np.random.randint(1,11,num_records_fact),
    'Patient_WaitTime': np.random.randint(5,180,num_records_fact),
    'Total_Billing_Amount': np.random.randint(500,50000,num_records_fact),
    'InsuranceCoveredAmount': np.random.randint(0,30000,num_records_fact),
    'Patient_Covered_Amount': np.random.randint(0,20000,num_records_fact)
})

# -----------------------------
# Merge Related Columns from Dimensions (4-6 per ID)
# -----------------------------
Fact_Visits = Fact_Visits.merge(Dim_Patient, on='P_PatientID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Doctor, on='D_DoctorID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Hospital, on='H_HospitalID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Department, on='Dept_DepartmentID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Insurance, on='I_InsuranceProviderID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Date, on='D_DateID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Payment, on='PM_PaymentID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_Room, on='R_RoomID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_DoctorDept, on='DD_DoctorDeptID', how='left')
Fact_Visits = Fact_Visits.merge(Dim_VisitType, on='VT_VisitTypeID', how='left')

# -----------------------------
# Save to CSV
# -----------------------------
Fact_Visits.to_csv('Fact_Visits_Denormalized.csv', index=False)
print("Fact_Visits CSV generated with 500,000 records and 10 IDs with related columns!")
